Plugins are the main way that you can extend the Web Audit service. They allow to you create themes, metrics, and authorization services amongst other things.

In this guide, we will walk through the process of creating a plugin that checks for the amount of times a phrase is used on a given page and calculates a score based on that calculation.

## PhpStorm Integration

It is highly recommended to use an IDE for autocompletion and extracting of interfaces to make creating a plugin easier. PhpStorm is a great IDE that will be referenced; however, links to the appropriate code will also be included for you to follow along with.

## Other Plugin Docs

For this tutorial, we will create a metric plugin, but you can reference other documentation for other types of plugins you can create:

- link 1
- link 2

## Directory Structure

You only really need three files to create a metric and integrate it with Web Audit. You will also need to edit a configuration file, but that file already will exist in your codebase. To begin, create a directory with the namespace you want to use. Try to be semantic in creating it. The directory name is only important when adding it to the configuration file; however, it helps to scan and navigate your codebase when files are semantically-named.

```
- MyPlugin
-- src
---| Metric.php # actual metric
---| Plugin.php # configuration
-- www
---| Metric.tpl.php # description for the overview page
```

## Creating Plugin.php

Web Audit uses a naming convention to find files to include for plugins. The `Plugin.php` file contains information on plugin names, descriptions, and code for handling installation and updates to the plugin. You might be tempted to name your plugin file after your metric, but if you create a file with any other name than `Plugin.php` it won't be recognized by Web Audit.

After you create your file, you will need to implement the `PluginInterface`. Your IDE, e.g. PhpStorm, can help you extract the methods and `use` statements that your plugin has to implement and include without you needing to copy and paste anything manually. If you do not use an IDE with this functionality, you can look at https://github.com/CuBoulder/site_master/blob/master/plugins/example/src/Plugin.php to get started.

The name and description methods are the only functions you'll need to change initially. For the listener's method, you can erase or comment that code out for now.

## Creating Metric.php

The meat and potatoes of your metric will live in this class. You can use your IDE to add the interface methods you need to implement or copy the code at https://github.com/CuBoulder/site_master/blob/master/plugins/example/src/Metric.php.

While you can create a "pass/fail" metric via the `isPassFail()` method, we will keep that as `false` since we are creating a metric that will include a score.

...how to get the scan for the page? The compiled headless results should live somewhere where all the metrics have access to it.

## Creating Metric.tpl.php

On the metric overview page, `metrics/`, you have the option of including a description for your metric where you can use PHP to generate markup. Once again, the file has to be named `Mertic.tpl.php` and live in the `www` directory or else your template won't register with the theme layer.




