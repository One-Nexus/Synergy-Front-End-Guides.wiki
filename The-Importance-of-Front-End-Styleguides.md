## Overview

> _Front-end style guides are a modular collection of all the elements in your product’s user interface - [Nielsen Norman Group](https://www.nngroup.com/articles/front-end-style-guides/)_

For the sake of argument, there isn't much difference between a front-end styleguide and a UI component library - they both set out to achieve the same goal, and that is to ensure quality and consistency in your product's UI. They also have the added bonus of improving efficiency when developing front-ends. Whatever the initial overhead of creating a front-end styleguide for your project (or implementing a third-party one), the benefits of increased long-term productivity and quality are invaluable. An important point to note is that a front-end styleguide is a _deliverable_ (if you maintain your own), acting as a tool to be used by the team.

> [NNGroup have a great page on front-end styleguides](https://www.nngroup.com/articles/front-end-style-guides/)

It would be useful to know exactly "how" having a front-end styleguide leads to improved productivity and quality, which is what this guide will attempt to bring to light. To recap from the previous [Synergy Values](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values) guide, some goals when dealing with website/webapp code might be to create a product that is:

* maintainable
* scalable
* performant
* aesthetic
* practical
* DRY

Front-end styleguides assist with all of these points, which all add up to increased efficiency and productivity.

## Purpose of Front-End Styleguides

### Bridge Between Front-End Dev and Design/UX

One of the main benefits of having a front-end styleguide is that is provides a bridge between design/UX and the front-end. This gives designers the reassurance that their designs are being implemented properly, and facilitates the process of making design changes, spawning more engagement between designers and UI developers as they work towards the same end goal. This naturally will lead to a more consistent and improved look and feel for your product.

### UI Component Library

Since the front-end styleguide is a deliverable, it will be consumed as a dependency by the application (the product). Having a UI component library allows developers to rapidly build application views without having to worry too much about how it will look, as they will have the confidence that the components they are using have been specially designed and tested for its purpose. The component re-use and composability mean that developers can spend their time more efficiently when developing features and business requirements, and less time will be spent on testing and fewer UI bugs will be raised.

### Create Static Prototypes

Having a front-end styleguide means that prototyping new ideas and implementing new designs is a much quicker job, allowing designers to easily construct new layout variants which can then be used for testing. Without the overhead of requiring a backend system to implement the front-end, things like mobile/responsive testing and accessibility testing also become a lot easier to do. Your front-end styleguide could ultimately contain static copies of all of your application views acting as the "single source of truth", spoofing any data that's required for different views. This could make life easier for testers when they need to know how something should work and designs don't quite convey it.

## How to Create and Maintain a Front-End Styleguide

Before reading this section it is recommended to read the [Synergy Values](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values) guide, as it highlights several important concepts that are required for creating and maintaining front-end styleguides.

> [Checkout One-Nexus](#TODO) as an example of a front-end styleguide boilerplate

This section will focus more on the theory behind creating/maintaining front-end styleguides as opposed to the practice/technicalities.

Ensure you have the resources to maintain your own styleguide before setting out to create one as maintenance can be a full-time job; for an out-the-box boilerplate solution see [One-Nexus](#TODO).

### Project Architecture

Remember that a front-end styleguide is a deliverable; it should ideally be its own repository with its own development tools. As mentioned in the [Synergy Values article](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#2-project-architecture), a general starting point for a front-end styleguide is the following project structure: 

```
dist/
prototypes/
src/
|--modules/
|--tools/
```

...anything beyond this will likely be too subjective, but any code required for your UI components can fit into the above directories within `src/`.

### Choose Your Tech

This section is really only for those who are privileged enough to be able to choose the technology they work with, and if you're reading this you've probably already have an idea of what tech you'd use. A front-end styleguide in theory could just be pure HTML, CSS and JavaScript without the use of any frameworks, though in this day and age the chances are that you already have a favourite framework.

### Build Your Components

Hopefully you have a list of components from your design team; if not [One-Nexus](#TODO) comes with a collection of pre-made components covering the most common design needs that you can use. Remember to adhere to the [Synergy Values](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#synergy) when developing your components, ensuring they are tested and documented.

### Develop Static Prototypes

Once your component library is complete you can start using it to prototype static screens of your application, taking the opportunity to iron out any kinks with the components.

### Document Everything

Ensure that any installation/build steps are documented in a `README` file and that the project contains everything required to run, and remember to ensure that all components are documented as well.

### Maintenance

Realistically, in large teams the maintenance of the front-end styleguide can be a full-time job, and depending on the size of the team/project may even have several people working full time on maintenance. The following points are taken from the [Front End Roles at Scale: Front End vs UI](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Front-End-Roles-at-Scale:-Front-End-vs-UI) guide, and highlight some of the responsibilities for maintaining a front-end styleguide:

* Adheration to design styleguide
* Prototype implementations of components
* Conducting user-research on prototypes
* Documentation of components
* DX of components
* Testing of components

Any change to the styleguide should be a fully thought out one, and not haphazardly added to satisfy a single use-case. At first it may seem like minor changes take more time as they have to go through the proper processes, but over time as the styleguide matures much less time is spent fixing UI issues in the long-term.

## Conclusion

Hopefully this guide has highlighted the benefits of front-end styleguides, and shown how dedicating the time to maintaining one can pay off in the long run. Many companies have found great success by having their own styleguide, and they don't necessarily have to only be for huge tech companies. It's not too farfetched to argue that a team consisting of 3 front-end developers could increase productivity by having 1 person dedicated to maintaining a front-end styleguide whilst the other 2 use it to develop features.

With this conclusion in mind, the goal of One-Nexus is provide tools for helping you create your own front-end styleguides, as well as providing a front-end styleguide boilerplate complete with a UI component library.

###### Further reading:

* [Front End Roles at Scale: Front End vs UI](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Front-End-Roles-at-Scale:-Front-End-vs-UI)
* [Front-End Roles at Scale: Agile/SCRUM?](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Front-End-Roles-at-Scale:-SCRUM)

## UI Tools

### One-Nexus

<img src="https://raw.githubusercontent.com/esr360/One-Nexus/master/src/ui/images/logo.png" width="270">

> A toolkit for architecting and constructing modular front-end user-interfaces

[Github](https://github.com/esr360/One-Nexus) | [NPM](https://www.npmjs.com/package/one-nexus) | [Homepage](http://onenexus.io) | [Wiki](https://github.com/esr360/One-Nexus/wiki)

### Synergy

<img height="56px" src="http://www.onenexus.io/synergy/github-logo.png" />

> A front-end framework for creating modular, configurable and scalable UI components

[Github](https://github.com/esr360/Synergy) | [NPM](https://www.npmjs.com/package/Synergy) | [Wiki](https://github.com/esr360/Synergy/wiki)

### sQuery

<img height="56px" src="http://www.onenexus.io/squery/images/squery-logo.png?v=2" />

> Interact with DOM elements that follow the Synergy naming convention

[Github](https://github.com/One-Nexus/sQuery) | [NPM](#TODO) | [Wiki](https://github.com/One-Nexus/sQuery/wiki)

### Lucid

<img height="66px" src="http://www.onenexus.io/lucid/images/lucid-logo.png" />

> A set of Higher-Order Components for rendering UI elements that follow the Synergy naming convention

[Github](https://github.com/One-Nexus/Lucid) | [NPM](#TODO) | [Wiki](https://github.com/One-Nexus/Lucid/wiki)

### Polymorph

<img height="56px" src="http://www.onenexus.io/polymorph/images/polymorph-logo.png" />

> Style DOM elements that follow the Synergy naming convention (including BEM) using JavaScript

[Github](https://github.com/One-Nexus/Polymorph) | [NPM](#TODO) | [Wiki](https://github.com/One-Nexus/Polymorph/wiki)

### PAX5

<img height="56px" src="http://www.onenexus.io/pax5/images/pax5-logo.png" />

> A UI grid-system for React applications, styled with Polymorph

[Github](https://github.com/One-Nexus/PAX5) | [NPM](#TODO) | [Wiki](https://github.com/One-Nexus/PAX5/wiki)

### Cell

<img height="80px" src="http://onenexus.io/cell/images/cell-logo.png" />

> Style DOM elements that follow the Synergy naming convention (including BEM) using Sass

[Github](https://github.com/One-Nexus/Cell) | [NPM](#TODO) | [Wiki](https://github.com/One-Nexus/Cell/wiki)