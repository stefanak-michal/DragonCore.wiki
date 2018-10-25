## View & Layout
Default view file is automatically used like this: ```/views/<controller>/<method>.phtml```  
Layout files are in subdirectory ```/views/layout/```

You have a option to not use view or layout with set null.  
```
\core\View::gi()->setView(null);
\core\View::gi()->setLayout(null);
```

## Elements

To render element call: ```\core\View::renderElement('someName');```  
Renderer element is searched in directory like this ```/views/elements/sortName.phtml```

You have option to use "absolute" path like this ```\core\View::renderElement('/someName');```  
Result for file will be ```/someName.phtml```

## Variables

Everything setted with ```\core\View::gi()->set();``` is passed to layout and view.  
Variable $project_host is automatically passed to all renders (view, layout, element), it contains homepage url.
  
***
### Info

You have option to change default views directory and default view extension in ```/core/View.php```