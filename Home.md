Most issues with front-end development arise due to inconsistencies in various areas, leading to unpredictable and difficult to debug situations, leading to codebases which become unmanageable and maintainable. This guide aims to bring-to-light these areas so you and your team can establish the ground rules, as well suggest sensible recommendations for each area.

This guide makes no assumptions about your stack or the technology you use - because it is irrelevant. At the end of the day, technologies and frameworks are just tools to help get the job done, but unless your team is consistent with the below areas, no technology or framework will save your codebase, so it's important that you and your team are on the same page from the get-go.

* Naming convention
* Project architecture
* Code styleguide
* Separation of concerns
* DOM Window agreement

## Naming Convention

Perhaps the most crucial aspect to a maintainable front-end is the naming convention you use for your UI components, as it can impact other areas as well. If nothing else, having a solid convention that your entire team adheres to is likely enough to significantly impact your team's productivity, as it will shape how your team think about the UI, naturally pushing it to a more modular state.

### Synergy Naming Convention

The naming convention used by Synergy and Synergy projects follows the following structure:

```
[module-name][component-glue][component-name][modifier-glue][modifier-name]
```

This convention allows for syntactic flexibility whilst adhering to a standard philosophy.

The convention structures your UI into ergonomic modules and components that can optionally have modifiers. In essence, each page would be a collection of modules, and each module would be a collection of components.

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

#### Synergy-Compatible Naming Conventions

The following naming conventions just to happen to adhere to the Synergy naming convention philosophy, so are compatible with Synergy projects:

* BEM

#### Other Naming Conventions