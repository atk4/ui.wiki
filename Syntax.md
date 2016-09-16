Agile Toolkit 4.4 refactors the existing code of Agile Toolkit to be more concise, cleaner and be more modern.

## Creating Applications and Layouts

We can start by creating application:

``` php
$app = new \atk4\app\Web();
```

Actually application is not required for components, but I'll show how to use it anyway. Application allows you to define layout.

``` php
$app->setLayout(new \atk4\ui\Layout('fluid'));
```

You can use Layout provided by a different add-on too. Each layout may also support various templates. One template would be the default, but you can specify a different one.

``` php
$page = $app->addPage(new \atk4\ui\Page('welcome'));
```

This creates a named page within an application. Page will render inside Layout. Some applications will automatically provide page routing.

``` php
$app->execute();
```

Well, this will just run your entire application and do everything for you.

## Working with forms

Next lets look how a form can be used out of context. Suppose that you are using Wordpress and you just want to add a form. You will have to include Symantic UI yourself though and make sure JavaScript is initialized.

``` php
use \atk4\ui;

$form = new ui\Form();
// for custom forms new ui\Form\QuickSearch

$form->add(new ui\Field(), 'name');
$form->add(new ui\Field\Date(), 'birthdate');
// or
$form->addField('date', 'birthdate'); // 
```

Next how about using a model with a form

``` php
$form->setModel(new User($db), ['username', 'password']);
```

The way how buttons work is now a bit different:

``` php
$button = $form->add('Button', ['test', 'spot' => 'Buttons']);
```

With Semantic UI we can somewhat define actions. Here is nameless action:

``` php
$button->onClick(function($js) {
  return 'Test button clicked';
});
```

Form submission is pretty similar:

``` php
$form->addSubmit('Submit')
```

This would add a button that submits the form.


Finally, to get the form going:

``` php
$html = $form->getHTML();  // put on page
$js = $form->getJS();  // put inside on-ready block
```

## Full minimalistic CRUD example.

That's all you need to get a working CRUD on your page:

``` php
<?php
$db = new \atk4\data\Persistence($dsn);
$crud = new \atk4\ui\CRUD();

$crud->setModel(new Order($db));
$crud->render();
?>
<html>
  <head>
    <link rel="stylesheet" type="text/css" href="semantic/semantic.min.css">
    <script src="jquery/jquery-3.1.0.min.js"></script>
    <script src="semantic/semantic.min.js"></script>
    <script>
       $(function(){
           <?=$crud->getJS();?>
       });
    </script>
  </head>
  <body>
    <?=$crud->getHTML();?>
  </body>
</html>
```