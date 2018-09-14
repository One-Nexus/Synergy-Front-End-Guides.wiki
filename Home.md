Most issues with front-end development arise due to inconsistencies in various areas, leading to unpredictable and difficult to debug situations, leading to codebases which become unmanageable and maintainable. This guide aims to bring-to-light these areas so you and your team can establish the ground rules, as well suggest sensible recommendations for each area.

This guide makes no assumptions about your stack or the technology you use - because it is irrelevant. At the end of the day, technologies and frameworks are just tools to help get the job done, but unless your team is consistent with the below areas, no technology or framework will save your codebase, so it's important that you and your team are on the same page from the get-go.

###### Synergy

Synergy is a philosophy created to help lead to the creation of scalable UI products. It's core value is to isolate and reduce a UI into logical and meaningful domains to have a completely modular structure. One-Nexus provides tools to apply the Synergy philosophy to your website or webapp, but since Synergy is just a philosophy, you can can adhere to its values whilst using any tools or technologies.

Synergy values include:

* Separation of concerns
* Project architecture
* Naming convention
* Code styleguide
* Code reviews
* DOM Window agreement
* Cross-technology communication

## Separation of Concerns

Understanding how and when concerns should be separated is probably the most important aspect when developing software of any kind. Without a sensible separation of concerns, your whole project will never be able to stand on its own two feet. When deciding to separate concerns, it can be difficult to choose criteria on which to separate them. Some of our concerns when dealing with website/webapp code might be:

* file types/technology (`.js`, `.scss`, `.json`, `.hbs`)
* environment (server/client side)
* logic
* presentation
* accessibility
* origin (first/second/third-party software)
* importance

And some of our goals when dealing with website/webapp code might be to create a product that is:

* maintainable
* scalable
* performant
* practical

The nature of the goals and concerns means they are all intertwined into one confusing mess, so deciding how to cut and slice this mess is naturally a confusing process. With these concerns and goals considered, it should guide you into thinking about how to separate the concerns of your website/webapp. Decide how much weight each concern should hold, and compare your options.

It's likely you've already made a crucial separation of concerns, and that is separating your front-end code from your back-end code. This separation of concern is probably the most common example for websites/webapps. Think about the reasons why this separation makes sense. At the highest level, what is the biggest concern? The environment?

Within the front-end realm, traditionally the next most significant relationship to be concerned about is that of logic and presentation.

* Logic
* Presentation (styles)

This relationship has traditionally been the highest-level front-end concern due to technological limitations; we would historically use `JavaScript` for logic, and `CSS` for presentation as we didn't have much other choice. Today, however, we aren't ruled by technologies; we are ruled by concepts, giving rise to more modular and reusable approaches, leading to innovations such as [CSS-in-JS](https://hackernoon.com/all-you-need-to-know-about-css-in-js-984a72d48ebc) and [styled-components](https://www.styled-components.com/).

The question we are trying to answer here is essentially "what top level directories should exist in my front-end's `src` directory?". Our biggest concern as UI developers is ultimately the user-interface - which is the DOM we create. A DOM is split up into sections using HTML. Since we aren't thinking in technologies, but rather thinking in concepts, we can translate "HTML sections" into "UI components", and since we are thinking in a modular way, we can adapt this to "UI modules". 

```
src/
|--modules/
```

Now that we understand how and why we should choose to separate our concerns, we can apply these concepts to create the rest of our project architecture.

## Project Architecture

Perhaps the next most important aspect is the way you and your team organize the various files and folders that compose your project's front-end. There is likely no single "holy-grail" of architectures, but by looking at the various goals our architecture should attempt to achieve, we can certainly narrow it down.

A project architecture should be:

###### Intuitive

An ideal architecture will be intuitively navigable - you should be able to tell by looking at the architecture where to find something without resorting to searching for specific chunks of code.

###### Modular & extensible

Your architecture should allow for enough flexibility so that you can add and remove features with as little impact as possible. 

## Naming Convention

Perhaps the most crucial aspect to a maintainable front-end is the naming convention you use for your UI components, as it can impact other areas as well. If nothing else, having a solid convention that your entire team adheres to is likely enough to significantly impact your team's productivity, as it will shape how your team think about the UI, naturally pushing it to a more modular state.

### Synergy Naming Convention

> The Synergy naming convention is more or less identical to [BEM](https://en.bem.info/methodology/key-concepts/), just with different defaults and keywords - so for brevity and lack of wanting to re-invent the wheel, it is recommended to read more about BEM to understand the motivations behind and benefits of the convention

The naming convention used by Synergy and Synergy projects follows the following structure:

```
[module][component-glue][component][modifier-glue][modifier]
```

Which in BEM would be represented as:

```
[block][element-glue][element][modifier-glue][modifier]
```

This convention allows for syntactic flexibility whilst adhering to a standard philosophy.

The convention ensures your UI is structured into ergonomic modules and components that can optionally have modifiers to highlight difference in visual state. In essence, each page would be a collection of modules, and each module would be a collection of components.

###### HTML Example

```html
<div class="button_wrapper-large">...</div>
```

```yml
module-name: 'button'
component-glue: '_'
component-name: 'wrapper'
modifier-glue: '-'
modifier-name: 'large'
```

There is no substitute for consistency, so getting your team to agree upon a single convention is more important than the convention you ultimately choose - it's difficult to strictly follow an established convention and yield bad results (but not impossible). Other popular naming conventions include:

* OOCSS
* SMACSS
* ITCSS