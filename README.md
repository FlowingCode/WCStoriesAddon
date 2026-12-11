[![Published on Vaadin Directory](https://img.shields.io/badge/Vaadin%20Directory-published-00b4f0.svg)](https://vaadin.com/directory/component/wc-stories-addon)
[![Stars on vaadin.com/directory](https://img.shields.io/vaadin-directory/star/wc-stories-addon.svg)](https://vaadin.com/directory/component/wc-stories-addon)
[![Build Status](https://github.com/FlowingCode/WCStoriesAddon/actions/workflows/maven.yml/badge.svg)](https://github.com/FlowingCode/WCStoriesAddon/actions/workflows/maven.yml)
[![Vaadin Directory](https://img.shields.io/vaadin-directory/v/wc-stories-addon)](https://vaadin.com/directory/component/wc-stories-addon)
[![Javadoc](https://img.shields.io/badge/javadoc-00b4f0)](https://javadoc.flowingcode.com/artifact/org.vaadin.addons.flowingcode/wcstories-addon)

# WC Stories Add-on

Vaadin Flow Java integration of [@gugadev/wc-stories](https://www.npmjs.com/package/@gugadev/wc-stories)

## Features

* Displays a list of images as stories, in the style of social media stories
* Each story is shown for a configurable duration, with a progress bar, and then moves on to the next one (after the last one, it starts over)
* Click to go to the previous or next story
* Configurable starting story, size, border radius and shadow
* Optional placeholder for each story, shown until its image is loaded

## Supported versions

| Vaadin Version | Add-on Version |
|---|---|
| 23-25 | 2.x |
| 14 | 1.x |

## Online demo

[Online demo here](https://addonsv25.flowingcode.com/wcstories)

## Download release

[Available in Vaadin Directory](https://vaadin.com/directory/component/wc-stories-addon)

### Maven install

Add the following dependencies in your pom.xml file:

```xml
<dependency>
   <groupId>org.vaadin.addons.flowingcode</groupId>
   <artifactId>wcstories-addon</artifactId>
   <version>X.Y.Z</version>
</dependency>
```
<!-- the above dependency should be updated with latest released version information -->

```xml
<repository>
   <id>vaadin-addons</id>
   <url>https://maven.vaadin.com/vaadin-addons</url>
</repository>
```

SNAPSHOT versions are published to [GitHub Packages](https://github.com/FlowingCode/WCStoriesAddon/packages) (`https://maven.pkg.github.com/FlowingCode/WCStoriesAddon`), which requires authenticating with a GitHub token that has the `read:packages` scope.


## Building and running demo

- git clone repository
- mvn clean install jetty:run

To see the demo, navigate to http://localhost:8080/

## Release notes

See [here](https://github.com/FlowingCode/WCStoriesAddon/releases)

## Issue tracking

The issues for this add-on are tracked on its github.com page. All bug reports and feature requests are appreciated. 

## Contributions

Contributions are welcome. There are two primary ways you can contribute: by reporting issues or by submitting code changes through pull requests. To ensure a smooth and effective process for everyone, please follow the guidelines below for the type of contribution you are making.

#### 1. Reporting Bugs and Requesting Features

Creating an issue is a highly valuable contribution. If you've found a bug or have an idea for a new feature, this is the place to start.

* Before creating an issue, please check the existing issues to see if your topic is already being discussed.
* If not, create a new issue, choosing the right option: "Bug Report" or "Feature Request". Try to keep the scope minimal but as detailed as possible.

> **A Note on Bug Reports**
> 
> Please complete all the requested fields to the best of your ability. Each piece of information, like the environment versions and a clear description, helps us understand the context of the issue.
> 
> While all details are important, the **[minimal, reproducible example](https://stackoverflow.com/help/minimal-reproducible-example)** is the most critical part of your report. It's essential because it removes ambiguity and allows our team to observe the problem firsthand, exactly as you are experiencing it.

#### 2. Contributing Code via Pull Requests

As a first step, please refer to our [Development Conventions](https://github.com/FlowingCode/DevelopmentConventions) page to find information about Conventional Commits & Code Style requirements.

Then, follow these steps for creating a contribution:
 
- Fork this project.
- Create an issue to this project about the contribution (bug or feature) if there is no such issue about it already. Try to keep the scope minimal.
- Develop and test the fix or functionality carefully. Only include minimum amount of code needed to fix the issue.
- For commit message, use [Conventional Commits](https://github.com/FlowingCode/DevelopmentConventions/blob/main/conventional-commits.md) to describe your change.
- Send a pull request for the original project.
- Comment on the original issue that you have implemented a fix for it.

## License & Author

This add-on is distributed under Apache License 2.0. For license terms, see LICENSE.txt.

WC Stories Add-on is written by Flowing Code S.A.

# Developer Guide

## Getting started

Here is a simple example on how to try out the add-on component:

```java
WCStories wcstories = new WCStories(Arrays.asList("/images/story_1.png", "/images/story_2.png"));
wcstories.setHeight(655);
wcstories.setWidth(370);
```
## Special configuration when using Spring

By default, Vaadin Flow only includes `com/vaadin/flow/component` to be always scanned for UI components and views. For this reason, the add-on might need to be allowed in order to display correctly. 

To do so, just add `com.flowingcode` to the `vaadin.allowed-packages` property in `src/main/resources/application.properties`, like:

```
vaadin.allowed-packages = com.vaadin,org.vaadin,dev.hilla,com.flowingcode
```
 
More information on Spring scanning configuration [here](https://vaadin.com/docs/latest/integrations/spring/configuration/#configure-the-scanning-of-packages).
