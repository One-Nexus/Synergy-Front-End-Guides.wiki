Cell Query is a theoretical API that can be implemented to author styles for systems which have [Graphical User-Interfaces](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUIs) that are built using [_modular_ or _component_ based architectures](https://en.wikipedia.org/wiki/Component-based_software_engineering), where the available _styles_ exist as [_key:value_ pairs](https://en.wikipedia.org/wiki/Attribute%E2%80%93value_pair) (such as [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)).

CQ requires you to think about, and subsequently structure your UI using certain concepts. These concepts are abstract and can apply to any system. The concepts are not new, and may already apply to your existing system.

The key concepts of CQ are:

* Modules
* Components
* Sub-Components
* Modifiers
* Pseudo-States/Pseudo-Components
* Groups/Wrappers

### Modules

Modules are the core building blocks that your system's UI is made of. CQ would be used to author the styles for these Modules. How you choose to create and organise your Modules is up to you (though Modules should generally be reusable and composable).

> In [React](https://reactjs.org/) terms, you can consider Modules to be your system's [_Presentational Components_](https://medium.com/@yassimortensen/container-vs-presentational-components-in-react-8eea956e1cea)

* Modules can be nested within one another (for example, a Header module could contain a Button module) - generally, a Module nested within another Module can also be considered a [Component](#TODO) of the containing Module

### Components

Components are the optional building blocks that your modules are made of (simple Modules may not require the use of Components). As the name implies, Components are the individual components of your module.

* An element can simultaneously be a Module _and_ a Component (for example, a Header CTA Component can also be a Button Module) - generally, Modules nested within other Modules can also be though of as Components of the containing Module
* Components can be nested within other Components without having a direct visual relationship with the containing Component (for example, a Header Navigation Component may contain a Header CTA Component, whose styles should be consistent with other CTAs within the Header, and whose styles have no relationship with the Navigation)

### Sub-Components

> Sub-Components should generally be avoided

In some cases, your Module's Components may become complex and require child Components that have a direct visual relationship with their containing Component - for example, a Header Navigation Component may have child Item Components. These child Item Components should be thought of as Header Navigation Items, and not Header Items. So in this case, they would be thought of as Sub-Components (Components of a Component).

Modules should be granular enough that their Components do not require Sub-Components; in the above Header Navigation Item example, _Navigation_ should probably be abstracted into its own Module.

* Sub-Components can contain other Sub-Components (this REALLY should be avoided)
* Sub-Components can contain regular Components and other Modules without the nested Components/Modules having any visual relationship with the containing Sub-Component (for example, a Heaver Navigation Item Sub-Component could contain a a Header Link Component, whose styles should be consistent with other Links within the Header, and whose styles have no relationship with the Navigation Items)

### Modifiers

Modules, Components and Sub-Components can all have Modifiers. Modifiers represent stylistic modifications to an element. Elements may have any number of modifiers. For example, a Button Module may have Modifiers of `large` and `success`. Modifiers can also be thought of as an element's _visual state_ (for example, an Element may be `visible` or `hidden`).

### Pseudo-States/Pseudo-Elements

Pseudo-States and Pseudo-Elements [get their name from CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes). 

Pseudo-States are similar to Modifiers, except that they are handled by your [system's host language/DSL or framework](https://en.wikipedia.org/wiki/Domain-specific_language) (i.e - the logic to add/remove them does not depend on CQ authors - [such as CSS's `:hover` and `:active`](https://softwareengineering.stackexchange.com/questions/80389/can-css-be-considered-a-dsl)). They are typically directly bound to some interaction from the user (such as _hovering_ or _pressing_ a button).

Pseudo-Components are similar to Components, except that they are created by your [system's host language/DSL or framework](https://en.wikipedia.org/wiki/Domain-specific_language) (i.e - the burden of creating them does not depend on CQ authors - such as CSS's `:before` and `:after`).

### Groups/Wrappers

Certain elements may require grouping or wrapping, where the styles of the wrapping/grouping element depend on the contained child/children elements.

* A Group is a collection of the same element (for example, a collection of Buttons, or Navigation Items)