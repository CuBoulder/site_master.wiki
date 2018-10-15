Plugins are the main way that you can extend the Web Audit service. They allow to you create themes, metrics, pages, and authorization services amongst other things.

In this guide, we will walk through the process of creating a plugin that adds a page to list a table of contact information.

## PhpStorm Integration

It is highly recommended to use an IDE for autocompletion and extracting of interfaces to make creating a plugin easier. PhpStorm is a great IDE that will be referenced; however, links to the appropriate code will also be included for you to follow along with.

## Other Plugin Docs

For this tutorial, we will create a metric plugin, but you can reference other documentation for other types of plugins you can create:

- Metrics: https://github.com/CuBoulder/site_master/wiki/Creating-A-Graded-Metric-Plugin
- link 2

## Directory Structure

You only really need four files to create a page and integrate it with Web Audit. You will also need to edit a configuration file, but that file will already exist in your codebase. To begin, create a directory with the namespace you want to use. Try to be semantic in creating it. The directory name is only important when adding it to the configuration file; however, it helps to scan and navigate your codebase when files are semantically-named.

```
- MyPlugin
-- src
---| Listener.php # routing information
---| Plugin.php # configuration
---| Controller.php # logic for template
-- www
--- templates
---- html
-----| Template.tpl.php # page output
```

## Creating Plugin.php

Web Audit uses a naming convention to find files to include for plugins. The `Plugin.php` file contains information on plugin names, descriptions, and code for handling installation and updates to the plugin. You might be tempted to name your plugin file after your page, but if you create a file with any other name than `Plugin.php` it won't be recognized by Web Audit.

After you create your file, you will need to implement the `PluginInterface`. Your IDE, e.g. PhpStorm, can help you extract the methods and `use` statements that your plugin has to implement and include without you needing to copy and paste anything manually. If you do not use an IDE with this functionality, you can look at https://github.com/CuBoulder/site_master/blob/master/plugins/example/src/Plugin.php to get started.

You'll need to change the name and description methods, but the `getEventListeners()` method is where WebAudit gathers the routing, navigation, and theme information needed to add your page to the menu system. Let's look at some example code for that method.

```php
/**
 * Get an array of event listeners
 *
 * @return array
 */
function getEventListeners() {
  $listeners = [];
  $listener = new Listener($this);

  $listeners[] = array(
    'event' => RoutesCompile::EVENT_NAME,
    'listener' => array($listener, 'onRoutesCompile'),
  );

  // Can be ignored for this example.
  // $listeners[] = array(
    // 'event' => RegisterTheme::EVENT_NAME,
    // 'listener' => array($listener, 'onRegisterTheme'),
  // );

  $listeners[] = array(
    'event' => MainCompile::EVENT_NAME,
    'listener' => array($listener, 'onNavigationMainCompile'),
  );

  return $listeners;
}
```

You can see three listeners added in the code: one for any routes your plugin has, one for registering a theme, if needed, and one for adding your route to the menu. We will ignore the theme event listener since we are adding a page to whatever theme is active.

## Creating Listener.php

Once again, you will need to create the listener file with a very specific name or else WebAudit will not pick it up. You can extract the interface you will implement via your IDE or copy https://github.com/CuBoulder/site_master/blob/master/plugins/example/src/Listener.php into your plugin directory.

Only two methods are needed to complete our listener file.

```php
public function onRoutesCompile(RoutesCompile $event)
{
  $event->addRoute('/^directory\/list\/$/', __NAMESPACE__ . '\Listing');
}

public function onNavigationMainCompile(MainCompile $event)
{
  $event->addNavigationItem(\SiteMaster\Core\Config::get('URL') . 'directory/list/', 'Directory');
}
```

`onRoutesCompile()` matches the routing pattern to the controller we will use to prepare data for the theme layer. Here you can name the files whatever you want. Since I was creating a listing of data in a table, I called the file `Listing.php`. `onNavigationMainCompile()` adds a link pointing to `directory/list` into the main navbar menu with a title of `Directory`. 

## Listing.php Controller

Your controller will implement the `ViewableInterface` interface which only has two methods you'll need to implement. You can add an optional third method if you want to compile some data and send that to the template file.

```php
public function getURL() {
  return Config::get('URL') . 'directory/list/';
}

public function getPageTitle() {
  return 'Directory Listing';
}

public function getThemeData($route) {
  $path = $this->getFilepath($route);

  $reader = Reader::createFromPath(Config::get('ROOT_DIR'). '/plugins/foo/'. $path, 'r');
  $reader->setHeaderOffset(0);
  $records = (new Statement())->process($reader);

  return $this->recordsList($records);
}
```

The URL and page title methods are pretty self-explanatory...I'm nt sure how to inject data into Savvy and then access it in the template. I keep getting stuck on the `Savvy_ObjectProxy` class and how property access works within that class.

