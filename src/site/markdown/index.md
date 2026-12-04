About i18n Maven Plugin
=======================

Transforms and validates i18n resources for usage in Sling/AEM applications.

[![Maven Central](https://img.shields.io/maven-central/v/io.wcm.maven.plugins/i18n-maven-plugin)](https://repo1.maven.org/maven2/io/wcm/maven/plugins/i18n-maven-plugin)
[![Maven Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdevops.wcm.io%2Fmaven-download-data%2Fartifact-download-data.json&query=%24%5B'io.wcm.maven.plugins%3Ai18n-maven-plugin'%5D.downloads&label=downloads)](https://repo1.maven.org/maven2/io/wcm/maven/plugins/i18n-maven-plugin)


### Documentation

* [Usage][usage]
* [Plugin Documentation][plugindocs]
* [Changelog][changelog]


### Overview

It is very tedious to write sling i18n resource manually in this very verbose format<br/>
http://sling.apache.org/site/internationalization-support.html#InternationalizationSupport-SampleResources

This plugin allows to write the i18n resources in a very simple and compact format like:

* Java Properties file
* JSON file (allows nesting for building key hierarchies)
* XML file (allows nesting for building key hierarchies)

All those input files are transformed during maven build to the sling destination format in either JCR content JSON or XML format.

See [Usage][usage] for details.


### GitHub Repository

Sources: https://github.com/wcm-io/io.wcm.maven.plugins.i18n-maven-plugin


[usage]: usage.html
[plugindocs]: plugin-info.html
[changelog]: changes.html
