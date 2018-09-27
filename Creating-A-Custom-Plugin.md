Plugins are the main way that you can extend the Web Audit service. They allow to you create themes, metrics, and authorization services amongst other things.

In this guide, we will walk through the process of creating a plugin that checks for the amount of times a phrase is used on a given page and calculates a score based on that calculation.

# PhpStorm Integration

It is highly recommended to use an IDE for autocompletion and extracting of interfaces to make creating a plugin easier. PhpStorm is a great IDE that will be referenced; however, links to the appropriate code will also be included for you to follow along with.

# Other Plugin Docs

For this tutorial we will create a metric plugin, but you can reference other documentation for other types of plugins you can create:

- link 1
- link 2

# Creating The Metric Plugin

You only really need three files to create a metric and integrate it with Web Audit. You will also need to edit a configuration file, but that file already will exist in your codebase. To begin, create a directory with the namespace you want to use. Try to be semantic in creating it. The directory name is only important when adding it to the configuration file; however, it helps to scan and navigate your codebase when files are semantically-named.

# Creating Plugin.php

Web Audit uses a naming convention to find files to include for plugins. The `Plugin.php` file contains information on plugin names, descriptions, and code for handling installation and updates to the plugin. 


