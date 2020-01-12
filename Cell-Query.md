Cell Query is a theoretical API that can be implemented to author styles for systems which have [Graphical User-Interfaces](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUIs) that are built using [_modular_ or _component_ based architectures](https://en.wikipedia.org/wiki/Component-based_software_engineering), where the available _styles_ exist as [_key:value_ pairs](https://en.wikipedia.org/wiki/Attribute%E2%80%93value_pair) (such as [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)).

CQ requires you to think about, and subsequently structure your UI using certain concepts. These concepts are abstract and can apply to any system. The concepts are not new, and may already apply to your existing system.

The key concepts of CQ are:

* Modules
* Components
* Sub-Components
* Groups/Wrappers
* Modifiers
* States

### Modules

Modules are the core building blocks that your system's UI is made of. CQ would be used to author the styles for these Modules. How you choose to create and organise your Modules is up to you (though Modules should generally be reusable and composable).

> In [React](https://reactjs.org/) terms, you can consider Modules to be your system's [_Presentational Components_](https://medium.com/@yassimortensen/container-vs-presentational-components-in-react-8eea956e1cea)

* Modules can be nested within one another (for example, a Header module can contain a Button module) - generally, a Module nested within another Module can also be considered a [Component](#TODO) of the containing Module

### Components

Components are the optional building blocks that your modules are made of (simple Modules may not require the use of Components). As the name implies, Components are the individual components of your module.

* A node can simultaneously be a Module _and_ a Component (for example, a Header CTA Component can also be a Button Module) - generally, Modules nested within other Modules can also be though of as Components of the containing Module
* Components can be nested within other Components without having a direct visual relationship with the containing Component (for example, a Header Navigation Component may contain a Header CTA Component, whose styles should be consistent with other CTAs within the Header, and whose styles have no relationship with the Navigation)