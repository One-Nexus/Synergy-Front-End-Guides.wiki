Cell Query (Or Cell Query Stylesheets / CQSS) is a theoretical API that can be implemented to author styles for systems which have [Graphical User-Interfaces](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUIs) that are built using [_modular_ or _component_ based architectures](https://en.wikipedia.org/wiki/Component-based_software_engineering), where the available _styles_ exist as [_key:value_ pairs](https://en.wikipedia.org/wiki/Attribute%E2%80%93value_pair) (such as [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)).

The goal is to allow the style definitions for your system to exist as plain objects with keys and values, with as little logical overhead as possible, whilst still being as versatile in nature as something like CSS.

This page is intended to serve as the standard definition and documentation of Cell Query (CQ). As CQ is a theoretical API, in order for it to "work", you need an implementation. For a list of available implementations, [visit this page](#TODO).

## Introduction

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

## Core Fundamentals

CQ assumes your system can be styled using a pre-defined set of properties that can be assigned values ([Key-Value Pairs](https://en.wikipedia.org/wiki/Attribute%E2%80%93value_pair)), such as CSS. A collection of keys and values can be thought of as an _Object_. 

CQ also assumes that your UI is created using Modules/Components as defined by the [CQ Introduction](#TODO).

### One Object Per Module/Component/Sub-Component

The first thing to know is that the styles for a given Module should exist as a single object (containing the stylistic information for all Components/Sub-Components of the Module).

Within this object, Components/Sub-Components can be "targeted" in order to style them. You will only ever "target" a Component/Sub-Component once - all rules which affect the styles of the Component/Module will be added under the single target. **This concept is pivotal when is comes to understanding and using CQ**.

This differs to CSS, where you may target the same element multiple times in a _cascading_ fashion to apply different styles based on different rules:

```css
.header__nav {
  background: white;
}

.header--dark .header__nav {
  background: black;
}
```

In the above example, we have a Header Nav Component with a default background color of `white`; we want to style it with `black` instead if the parent Header Module has a `dark` Modifier.

In Sass, targeting the same element twice can effectively be eradicated by using the ampersand:

```scss
.header__nav {
  background: white;

  .header--dark & {
    background: black;
  }
}
```

...which is the same theory behind CQ, where the above may exist as something like (using JavaScript as the [DSL](https://en.wikipedia.org/wiki/Domain-specific_language)):

```js
const header = {
  nav: {
    background: 'white',

    '$-is-dark': {
      background: 'black';
    }
  }
}
```

Note that the Header Nav Component is only being "targeted" once. This means that the following is not logical with CQ (which, if you were used to CSS, you may be inclined to do if you wanted to style the Header Nav Component when the parent Header Module had a `dark` modifier):

```js
const header = {
  'is-dark': {
    nav: {
      background: 'black'
    }
  },

  nav: {
    background: 'white'
  }
}
```

...whilst this _grammatically_ makes sense, it _logically_ does not (within CQ) because you are targeting the same element (Header Nav Component) twice.

#### Sub-Components

Sub-Components have much the same relationship with Components as Components do with Modules, in terms of how they are "targeted", as seen by this example:

```js
const header = {
  nav: {
    ...

    item: {
      padding: '0.5em',
      ...
    }
  }
}
```

...here, we are targeting `Header Nav Item` Sub-Components and applying some padding to them. 

Don't be confused by the above snippet - you may think we are trying to say "target Header Item Components when they are inside the Header Nav Component" (allowing Header Item Components to also exists outside of Header Nav) - if we were trying to express this using CQ, we must first target the element we want to apply styles to (Header Item Components), _then_ we can specify the context (nested within Header Nav Component):

```js
const header = {
  item: {
    ...

    'in-nav': {
      padding: '0.5em',
      ...
    }
  }
}
```

...here, the `in-` part of the `in-nav` key tells CQ to apply styles to Header Item Components only when they are nested within the Header Nav Component ([learn more](#TODO)), whilst still allowing the raw Header Item Components to be styled, and without having to target any elements twice. In CQ, the ability to style the same element based on different conditions without having to target said element more than once is known as using _Context_.

### Context

In CQ, whenever we want to apply some styles to an element based on some condition, this condition is known as _Context_. Once we have ["targeted" an element](#TODO), that's it, all styles for all circumstances of the element in question are kept within this target.

Some desirable contexts may include things like:

* presence of a modifier/pseudo-state on the element
* existence of a parent element
* presence of a modifier/pseudo-state on a parent element

How to express these contexts in CQ depends on the specific nature of the context. Without digging too much into the API at this point, an overview of the possible CQ expressions is:

```js
{
  ...

  'is-{MODIFIER}': {
    // apply styles when specified Modifier is present on the Element
  },

  '{COMPONENT}-is-{MODIFIER}': {
    // apply styles when specified Modifier is present on the specified parent
    // Component 
  },

  '${MODULE}-is-{MODIFIER}': {
    // apply styles when specified Modifier is present on the specified parent
    // Module 
  },

  '$-is-{MODIFIER}': {
    // apply styles when specified modifier is present on the parent Module
  },

  ':{PSEUDO-STATE}': {
    // @TODO
  },

  '{COMPONENT}:{PSEUDO-STATE}': {
    // @TODO
  },

  '${MODULE}:{PSEUDO-STATE}': {
    // @TODO
  },

  '$:{PSEUDO-STATE}': {
    // apply styles when specified pseudo-state is present on the parent 
    // Module
  },

  'and-is-{MODIFIER}': {
    // apply styles when specified modifier is present on the previously 
    // scoped element, where the previously scoped element also has a context
    // of a present modifier, and where the previously scoped element is not 
    // the target element (e.g it is some parent element)
  },

  'and:{PSEUDO-STATE}': {
    // @TODO
  },

  'with-{COMPONENT}': {
    // @TODO
  },

  'with-${MODULE}': {
    // @TODO
  }
}
```

## API

@TODO