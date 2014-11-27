Next step, we'll build a simple restful api. By simple I mean, covers the 4 verbs (GET, POST, PUT, DELETE) and allows us to Create, Read, Update and Delete todo items.

## Todos Table Migration

Laravel migrations allow us to easily manage our database schema while maintaining it in our version control. 

For this tutorial, we'll have a list of todo items each with a title, notes, completion date and timestamps. To build this simply run the following command.

```
php artisan migrate:make create_todos_table --create=todos
```

Next open the generated file located in `app/database/migrations/` folder.

In the up method replace the content with the following stub

```php
Schema::create('todos', function(Blueprint $table)
{
	$table->increments('id');
	$table->string('title');
	$table->text('notes')->nullable();
	$table->timestamp('completed_at')->nullable();
	$table->timestamps();
});
```

Save and exit the file. In terminal, run the migrate command

```
php artisan migrate
```
**Note:** This tutorial assumes you know the basics of laravel and therefore shall not focus on explaining the basics.


## Todo Model

- In the models folder `app/models/`, create a new file called `Todo.php`. 
- In this file, create a class called Todo that extends Eloquent. 
- Add a protected property called dates and initialize it to ``` array('completed_at');```
- Add another protected property called guarded and initialize it to an empty array;

The final file should like as follows:

```php
<?php

class Todo extends Eloquent
{
	protected $dates = array('completed_at');

	protected $guarded = array();
}

```

## Todos Controller

With the model done, next we create the TodosController. To kickstart this step, we'll use the artisan command provided to create a resourceful controller. Simply run:

```
php artisan controller:make TodosController
```

Open the file TodosController.php located in app/controllers and perform the following steps:
- Delete the create and edit methods. We won't need them when building a restful api.
- Update the index method to get a list of all todo items. To achieve this, add the stub below in the index method
```php
return Todo::all();
```
- Update the store method to create a new todo item
```php
return Todo::create(Input::only('title','notes','completed_at'));
```
- Update the show method to return a todo item based on the id
```php
return Todo::findOrFail($id);
```
- Update the update method to update the todo item provided
```php
$todo = Todo::findOrFail($id);
$todo->update(array_filter(Input::only('title','notes','completed_at')));
return $todo;
```
_**Note** Array filter cleans up the array removing null and false values. Use it only when you have no value that can be set to false._

Update the destroy method to delete the given todo item
```php
Todo::destroy($id);
return;	
```

The final TodosController class should like as follows
```php
class TodosController extends \BaseController {

/**
 * Display a listing of the resource.
 *
 * @return Response
 */
public function index()
{
	return Todo::all();
}


/**
 * Store a newly created resource in storage.
 *
 * @return Response
 */
public function store()
{
	return Todo::create(Input::only('title','notes','completed_at'));
}


/**
 * Display the specified resource.
 *
 * @param  int  $id
 * @return Response
 */
public function show($id)
{
	return Todo::findOrFail($id);
}


/**
 * Update the specified resource in storage.
 *
 * @param  int  $id
 * @return Response
 */
public function update($id)
{
	$todo = Todo::findOrFail($id);
	$todo->update(array_filter(Input::only('title','notes','completed_at')));
	return $todo;
}


/**
 * Remove the specified resource from storage.
 *
 * @param  int  $id
 * @return Response
 */
public function destroy($id)
{
	Todo::destroy($id);
	return;
}
```

This is a very basic controller with no validation, no custom response but it will work.

## Routes

The final step, create a route for our controller. In `app/routes.php` simply add the line
```php
Route::resource('todos','TodosController');
```

In the next step, we'll write basic test to test our api as is. For now, you can use postman to try out the api. 

Next Step: Write automated tests for our api