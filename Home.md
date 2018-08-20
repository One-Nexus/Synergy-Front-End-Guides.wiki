Most issues with front-end development arise due to inconsistencies in various areas, leading to unpredictable and difficult to debug situations, leading to codebases which become unmanageable and maintainable. This guide aims to bring-to-light these areas so you and your team can establish the ground rules, as well suggest sensible recommendations for each area.

This guide makes no assumptions about your stack or the technology you use - because it is irrelevant. At the end of the day, technologies and frameworks are just tools to help get the job done, but unless your team is consistent with the below areas, no technology or framework will save your codebase, so it's important that you and your team are on the same page from the get-go.

* Naming convention
* Project architecture
* Code styleguide
* Code reviews
* Separation of concerns
* DOM Window agreement
* Cross-technology communication

## Naming Convention

Perhaps the most crucial aspect to a maintainable front-end is the naming convention you use for your UI components, as it can impact other areas as well. If nothing else, having a solid convention that your entire team adheres to is likely enough to significantly impact your team's productivity, as it will shape how your team think about the UI, naturally pushing it to a more modular state.

### Synergy Naming Convention

> The Synergy naming convention is more or less identical to [BEM](https://en.bem.info/methodology/key-concepts/), just with different defaults and keywords - so for brevity and lack of wanting to re-invent the wheel, it is recommended to read more about BEM to understand the motivations behind and benefits of the convention

The naming convention used by Synergy and Synergy projects follows the following structure:

```
[module-name][component-glue][component-name][modifier-glue][modifier-name]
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

## Project Architecture

Perhaps the next most important aspect is the way you and your team organize the various files and folders that compose your project's front-end. There is likely no single "holy-grail" of architectures, but by looking at the various goals our architecture should attempt to achieve, we can certainly narrow it down.

A project architecture should be:

###### Intuitive

An ideal architecture will be intuitively navigable - you should be able to tell by looking at the architecture where to find something without resorting to searching for specific chunks of code.

###### Modular & extensible

Your architecture should allow for enough flexibility so that you can add and remove features with as little impact as possible. 