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