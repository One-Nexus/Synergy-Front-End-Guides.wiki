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
* Modules, along with [Components](#TODO), are considered _Elements_

### Components

Components are the optional building blocks that your modules are made of (simple Modules may not require the use of Components). As the name implies, Components are the individual components of your module.

* An element can simultaneously be a Module _and_ a Component (for example, a Header CTA Component can also be a Button Module) - generally, Modules nested within other Modules can also be though of as Components of the containing Module
* Components can be nested within other Components without having a direct visual relationship with the containing Component (for example, a Header Navigation Component may contain a Header CTA Component, whose styles should be consistent with other CTAs within the Header, and whose styles have no relationship with the Navigation)
* Components, along with [Modules](#TODO), are considered _Elements_

### Sub-Components

> Sub-Components should generally be avoided

In some cases, your Module's Components may become complex and require child Components that have a direct visual relationship with their containing Component - for example, a Header Navigation Component may have child Item Components. These child Item Components should be thought of as Header Navigation Items, and not Header Items. So in this case, they would be thought of as Sub-Components (Components of a Component).

Modules should be granular enough that their Components do not require Sub-Components; in the above Header Navigation Item example, _Navigation_ should probably be abstracted into its own Module.

* Sub-Components can contain other Sub-Components (this REALLY should be avoided)
* Sub-Components can contain regular Components and other Modules without the nested Components/Modules having any visual relationship with the containing Sub-Component (for example, a Heaver Navigation Item Sub-Component could contain a a Header Link Component, whose styles should be consistent with other Links within the Header, and whose styles have no relationship with the Navigation Items)
* Sub-Components are still considered Components for all intents and purposes

### Modifiers

Modules, Components and Sub-Components can all have Modifiers. Modifiers represent stylistic modifications to an element. Elements may have any number of modifiers. For example, a Button Module may have Modifiers of `large` and `success`. Modifiers can also be thought of as an element's _visual state_ (for example, an Element may be `visible` or `hidden`).

### Pseudo-States/Pseudo-Elements

Pseudo-States and Pseudo-Elements [get their name from CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes). 

Pseudo-States are similar to Modifiers, except that they are handled by the CQ implementation (i.e - the logic to add/remove them does not depend on CQ authors - such as CSS's `:hover` and `:active`). They are typically directly bound to some interaction from the user (such as _hovering_ or _pressing_ a button).

Pseudo-Components are similar to Components, except that they are created by the CQ implementation (i.e - the burden of creating them does not depend on CQ authors - such as CSS's `:before` and `:after`).

Pseudo-States and Pseudo-Elements can be [styled using a special API](#TODO), compared with regular Modifiers/Components.

### Groups/Wrappers

Certain elements may require grouping or wrapping, where the styles of the wrapping/grouping element depend on the contained child/children elements.

In CQ this would be assumed to be handled by a Group/Wrapper Module, with a passed Modifier relating it to the elements which it contains. For example, a collection of Button Modules could be grouped by a Group Module with a passed `Button` modifier, or a Header Module could be wrapped by a Wrapper Module with a passed `Header` Modifier.

* A Group can be a collection of the same element (for example, a collection of Buttons, or Navigation Items)
* A Wrapper is a wrapping element for a separate, single element (for example, a Header Module may have a wrapping element for positioning purposes)

The stylistic information pertaining to the separate instances of a Group/Wrapper Module are better suited with the styles for the elements that are being grouped/wrapped (it makes more sense to keep the Button Group styles in the same location as the rest of the Button styles), so CQ caters for this by allowing you to style Group/Wrapper elements as if they were effective Components of the element(s) being grouped/wrapped.

> In CQ, a Group can _only_ contain instances of the same Module/Component, and a Wrapper can _only_ contain a single Module/Component - for all other use-cases, you should create bespoke Modules/Components

