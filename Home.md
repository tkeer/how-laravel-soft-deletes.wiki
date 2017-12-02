<p>Laravel’s SoftDelete is the combination of two things&nbsp;</p><ol><li>A global scope to limit soft deleted records.</li><li>An overridden eloquent’s delete method to insert fresh timestamps instead of actually deleting the records.</li></ol><p>You see how simple is that, it just ask eloquent two things and these are</p><h3>1) Global Scope</h3><p>The first thing it asks is, hey eloquent, whenever you want to retrieve any record from the database, you are going to add just one more ‘where condition’ to the query. And that condition is <em>whereNull(DELETED_AT)</em>, which means just retrieve only those records whose <em>deleted_at</em> column is null (non soft-deleted records)</p><h3>2) Overridden Delete Method</h3><p>And the second thing it asks is, hey eloquent, whenever you want to delete any record, you are going to call my delete method instead of your default delete method. What I am going to do in this method is, instead of actually deleting records, I will put fresh timestamps at <em>deleted_at</em> column.</p><h2>Code Demonstration</h2><p>Let's have a look at the code and see how these things are actually implemented in there.</p><p>So whenever we want to soft-delete our records, we use <em>SoftDeletes</em> trait in our model which is&nbsp;<em>Illuminate\Database\Eloquent\SoftDeletes</em>, right! Let's start from <em>SoftDeletes</em> trait and see what’s going on there.</p><p>There are many methods you will see but the most important method is <em>bootSoftDeletes()</em>.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\SoftDeletes.php</em></p>

```php
public static function bootSoftDeletes(){   
  static::addGlobalScope(new SoftDeletingScope);
}
```


<p>This method adds global scope to the modal which does the rest of the job. This method is called by eloquent whenever eloquent is created. If you wanna see how it gets called then let's jump to constructor of the eloquent modal.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Model.php</em></p>

```php
public function __construct(array $attributes = []){
   $this->bootIfNotBooted();
   $this->syncOriginal();
   $this->fill($attributes);
}
```

<p>The method of our interest is <em>bootIfNotBooted()</em>.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Model.php</em></p>

```php
protected function bootIfNotBooted(){
  if (! isset(static::$booted[static::class])) {
    static::$booted[static::class] = true;
    $this->fireModelEvent('booting', false);
    static::boot();
    $this->fireModelEvent('booted', false);
  }
}
```

<p>the method of our concern here is <em>static::boot()</em>.</p>

```php
protected static function boot(){
  static::bootTraits();
}

protected static function bootTraits(){

  $class = static::class;

  foreach(class_uses_recursive($class) as $trait) {

    if(method_exists( $class$method='boot'.class_basename($trait))) {
        forward_static_call([$class, $method]);
    }

   }

}
```


<p>In brief, this method calls function of every trait in the modal whose name matches bootTraitName type signature i.e. bootMagicTrait for MagicTrait.</p><p>In our case of <em>SoftDeletes</em> trait, it is <em>bootSoftDeletes()</em>;</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\SoftDeletes.php</em></p>



```php
public static function bootSoftDeletes(){
  static::addGlobalScope(new SoftDeletingScope);
}
```


<p>So this is the boot method of our <em>SoftDeletes</em> trait and it’s just adding a global scope <em>SoftDeletingScope</em> which we've already discussed.</p><p>Now it's time to jump to <em>SoftDeletingScope</em>.</p>


```php
class SoftDeletingScope implements Scope{
  
  public function apply(Builder $builder, Model $model){
    $builder->whereNull($model->getQualifiedDeletedAtColumn());
  }


  public function extend(Builder $builder){    

    foreach ($this->extensions as $extension) {      
      $this->{"add{$extension}"}($builder);
    }

    $builder->onDelete(function (Builder $builder) {
      $column = $this->getDeletedAtColumn($builder);

      return $builder->update([
        $column => $builder->getModel()->freshTimestampString(),
       ]);
    
    });

  } //extend function ends here


} //class ends here
```


<p>The two important methods here are <strong>extends</strong> and <strong>apply</strong>. Eloquent calls both methods at some point of the execution.&nbsp;</p><p>In brief words, the <strong>extend</strong> method is called whenever we build new query for the model (it's time when eloquent apply global scopes) and <strong>apply</strong> method is called whenever we retrieve new records through model.</p><h3><strong>Extend method:</strong></h3><p>Whenever we build query for any model, function <em>newQuery()</em> is called.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Model.php</em></p>


```php
public function newQuery(){
  $builder = $this->newQueryWithoutScopes();

  foreach ($this->getGlobalScopes() as $identifier => $scope) {

    $builder->withGlobalScope($identifier, $scope);

  }

  return $builder;
}
```



<p>This calls <em>withGlobalScope</em> method.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Builder.php</em></p>



```php
public function withGlobalScope($identifier, $scope){

  $this->scopes[$identifier] = $scope;

  if (method_exists($scope, 'extend')) {
    $scope->extend($this);
  }

  return $this;
}
```


<p>and this method calls <strong><em>extend</em></strong> method of the scope given to it.&nbsp;</p><p>Let's jump to our extend method of <em>SoftDeletingScope</em>.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\</em>SoftDeletingScope<em>.php</em></p>


```php
public function extend(Builder $builder){
  
  foreach ($this->extensions as $extension) {
    $this->{"add{$extension}"}($builder);
  }


  $builder->onDelete(function (Builder $builder) {

    $column = $this->getDeletedAtColumn($builder);

      return $builder->update([
        $column => $builder->getModel()->freshTimestampString(),
      ]);

   });


}
```



<p>And in our extend method of <em>SoftDeletingScope</em>, we do two things.&nbsp;</p><p>In the first part of of method, it just add some methods (macros) to query builder which you can call for specific purpose like <em>forceDelete</em>.</p><h3>Builder's onDelete method</h3><p>The second and most important thing is, we are overriding default delete method with our own method, which will be get called whenever any record is being deleted.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\</em>SoftDeletingScope<em>.php</em></p>


```php
$builder->onDelete(function (Builder $builder) {

    $column = $this->getDeletedAtColumn($builder);

    return $builder->update([
        $column => $builder->getModel()->freshTimestampString()
    ]);

});
```


<p>What we are doing here is instead of actually deleting any record, we are just updating <em>deleted_at</em> column with fresh timestamps.&nbsp;</p><h3>Apply method:&nbsp;</h3><p>This method is called whenever we try to retrieve new record from the database.</p><p>It's actually gets called from eloquent’s get method which is called by model's data retrieving methods like first, find, all or by user himself after any where clause.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Builder.php</em></p>


```php
public function get($columns = ['*']){

  $builder = $this->applyScopes();

  $models = $builder->getModels($columns);

  if (count($models) > 0) {
    $models = $builder->eagerLoadRelations($models);
  }

  return $builder->getModel()->newCollection($models);

}
```



<p>this method calls&nbsp;<em>applyScopes</em></p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\Builder.php</em></p>


```php
public function applyScopes(){
  if (! $this->scopes) {
    return $this;
  }

  $builder = clone $this;

  foreach ($this->scopes as $scope) {

    $builder->callScope(function (Builder $builder) use ($scope) {
      if ($scope instanceof Closure) {
        $scope($builder);
      } elseif ($scope instanceof Scope) {
        $scope->apply($builder, $this->getModel());
      }

    });
  }
  return $builder;
}
```


<p>The code of our interest is $scope-&gt;apply, which call apply method of specific scope.</p><p>And what our <em>apply</em> method does is, add a where clause to the query builder to restrict soft deleted columns.</p><p>File:&nbsp;<em>Illuminate\Database\Eloquent\</em>SoftDeletingScope<em>.php</em></p>


```php
public function apply(Builder $builder, Model $model){
  $builder->whereNull($model->getQualifiedDeletedAtColumn());
}
```

<p>And what our apply method does is, add a where clause to the query builder to restrict soft deleted columns.</p><p>Happy coding :)</p>