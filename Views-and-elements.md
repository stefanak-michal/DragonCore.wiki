## Template system

None! Why to add more complexity and slowness? You can write html and insert php pieces into it. It's fast and it works without the need to learn something new.

## View & Layout

**Singleton View::gi() access main instance. But you can create instances as many you want with `new View()`.**

In this description below is used _```<View>```_ because of different options to approach.

Default directory for view/layout/element files is `views` in root. You can change it in config through key `viewsDirectory`.

Automatically view file is loaded like this:  
```<root>/views/<controller>/<method>.phtml```  

If you want to set custom view, you can set "view" this way:  
```<View>->view('hp/test');```  
It will load a file from:  
```<root>/views/hp/test.phtml```  

You can use "absolute" path from root, if you start with slash:  
```<View>->view('/something/foo');```  
Then result will be:  
```<root>/something/foo.phtml```

Layouts files works same way.

You have a option to not use view or layout with set null. If view is a null, layout is automatically ignored.  
```
<View>->view(null);
<View>->layout(null);
```

## Elements

To render a element you need to instantiate class View.

Example:  
```echo (new \core\View('elements/bar'))->render();```  
Rendered element will be  
```<root>/views/elements/bar.phtml```  

Constructor also accepts variables and layout.

## Variables

Everything setted with ```<View>->set();``` and ```<View>->vars();``` is passed to layout and view.  

