## Overview

In today's world, it's very popular to create single-page React applications that use Redux to manage the application's state, with a narrative of "the UI is a visual representation of the app's current state". The theory is that having a single store to manage your application's state makes it easier to manage updates to the DOM by keeping everything in sync. If using React/Redux, these updates to the DOM will be controlled by React's [State & Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html).

Essentially:

* A change to the state is triggered
* A React component listening to changes picks up the state change and re-renders itself with the new information, updating the DOM as appropriate

### Global/Redux State vs Local/Component State

The first thing to acknowledge is that there is both a global/Redux state, and a local/Component state. The debate of whether to handle all state globally through Redux or whether to also utilise a Component's state with `setState()` is [already a highly-debated topic](https://redux.js.org/faq/organizing-state#organizing-state-only-redux-state), so let's first attempt to clear this up.

There are fundamentally two types of DOM updates that can be made:

* Updates based on changes to internal application state (e.g. user becomes logged in)
* Updates based on direct interactions from the user (e.g. user clicks something)

We're going to look at how these two distinct types of DOM updates can be mapped to global and local state respectively.

Whilst updates to the internal application's state (such as updating an `isLoggedIn` property from `false` to `true`) are usually in some round-about way triggered by a user's interaction (e.g by filling out a login form and clicking the "submit" button), these types updates are not the *direct* result of a user's interaction (i.e in this case the server must respond with a successful login response before updating `isLoggedIn` to `true`). An update that would be the *direct* result of a user's interaction would be opening an accordion when the user clicks the "toggle" button, or closing a popup when the user clicks the "close" button.

It's important to realise that the different types of updates are determined by their context and not by their substance. For example, an accordion being opened or a popup being closed may not always be the direct result of a user's interaction; perhaps you want to open an accordion or close a popup after a user has successfully logged in, or after a user has been idle for 30 minutes etc.

Putting all of this into context means that we can treat all required DOM updates based on a user's direct interaction as local state, and leaving all other DOM updates (which will generally be driven by business-logic) to the global state. So for example, if a hypothetical accordion DOM element needs to add a CSS class of `open` when the user clicks its respective toggle button, the logic for this should be handled locally, and the global state should have no awareness of it happening.

This would effectively separate all UI/presentation-driven state changes completely from the Redux store, leaving the Redux store to handle only business-driven state changes (separating business logic from presentation logic is not a new concept). When you consider the type of DOM updates that each type of state is responsible for, you may notice a consistent pattern; which is that UI/presentation-driven state changes normally only change CSS class names on DOM elements (for example to toggle visibility), whereas business-driven state changes normally change the inner contents of DOM elements (for example to replace the header contents with a logged-in view).

## The Problem

With an understanding that we want to be separating UI-driven state changes from business driven state changes, the question begs why use React's `setState` method to handle UI-driven DOM updates at all? Do we really need to use a [Stateful Component](https://code.tutsplus.com/tutorials/stateful-vs-stateless-functional-components-in-react--cms-29541) when creating generic UI components that have no dependency on the Redux store? If we consider not doing so, then we can harness the following benefits:

* Ability to use Functional Components
* Theoretically lose React as a dependency (assuming a JSX standard, i.e no `class Hello extends React.Component`)
* Ability to use vanilla JavaScript to handle user interactions by directly manipulating the DOM (UI interactions can be encapsulated into their own portable realm)

As useful as React's `setState` method is, it's more tailored to making changes in [container components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) based off updates to the Redux store, as opposed to trivial DOM updates like adding/removing classes based on a click event. Let's look at a barebones example of adding a class to a DOM element when the element is clicked, using a Class Component and React's `setState` method:

```js
class MyComponent extends React.Component {
    constructor(props) {
        super(props);
        this.state = {
            active: false;
        }
        this.handleClick = this.handleClick.bind(this);
    }

    handleClick() {
        this.setState((prevState) => ({ active: !prevState.active }));
    }

    render() {
        return (
            <div className={this.state.active ? 'active' : null} onClick={this.handleClick}>
               {this.props.text}
            </div>
        );
    }
}
```

> Editor's note: The above code may look better when using [React Hooks](https://reactjs.org/docs/hooks-intro.html)

The question has to be asked, why is the above better than:

```jsx
const MyComponent = (props) => (
    <div onClick={handleClick}>{props.text}</div>
);

function handleClick(event) {
    event.target.classList.toggle('active');
}
```

...which would achieve the exact same thing, except we are directly manipulating the DOM, which is normally considered a big no-no in React. But when we consider the reason why it's considered a big no-no, which is because it makes managing state more difficult, we know we don't have to be concerned with this because our UI state is considered to be totally separate from the global/Redux state. In essence, we know in advance that UI states will never be competing with content/business states, so if we add a class of `active` to a div when clicked to update its visual state, we know that no property in the Redux store will become out-of-sync, because the Redux store is only concerned with the content of the div (e.g. show different content for logged in user), and not how the content is presented.

If you needed to apply the `active` class based off some global application state, you would handle this from a container component, and update the functional component like so:

```jsx
const MyComponent = ({ active, ...props }) => (
    <div onClick={handleClick} className={active ? 'active' : null}>
        {props.text}
    </div>
);

function handleClick(event) {
    event.target.classList.toggle('active');
}
```

...effectively allowing the functional component to be `active` by default by passing a prop. A container component could make use of component re-rendering to re-render the functional component as active based off any piece of data that returns a `truthy` value. The container component for this example may resemble:

```js
class MyContainer extends React.Component {
    ...

    render() {
        return (
            <MyComponent active={this.state.isLoggedIn} />
        );
    }
}
```

The only way an accordion's active state could become out-of-sync would be if the Redux store had some property that directly referenced the accordion's `active` state, in which case this wouldn't be updated when the user toggles the accordion by clicking. As we have decided not to use the global/Redux state to manage UI states, this will never be the case. The Redux store should have no awareness that an accordion even exists, let alone whether it's open or closed.

### Complex Interactions

The above example of adding a class to an element when clicked is a trivially easy interaction to conceive, but a real-life example may be more complicated, and may involve having to find parent/child DOM elements from the event target. When manipulating DOM elements directly, it's important to have a solid [naming convention](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention) so that targeting parent/child DOM elements can be done reliably. 

## The Solution

To summarise the problem, it's the need to separate business and presentation state whilst not relying on React's `setState()` method to handle trivial presentation state changes (i.e. DOM updates relating to presentation, triggered by user interactions). In which case the solution is to simply not use `setState()` and instead use native JavaScript for such DOM updates. Since such updates are the result of a user interaction (typically a `click` event) that will be handled by a prop on a React Component (e.g. `onClick`) then an [Event Object](https://developer.mozilla.org/en-US/docs/Web/API/Event) will always be passed to any event handlers, from which the clicked DOM element can be retrieved via `event.target`, from which any parent/child DOM elements of interest can be retrieved.

Consider the following `<Accordion>` component:

```jsx
const Accordion = () => (
    <div className='accordion'>
        <div className='accordion__panel'>
            <div className='accordion__title' onClick={handleClick}>foo</div>
            <div className='accordion__content'>fizz</div>
        </div>

        <div className='accordion__panel'>
            <div className='accordion__title' onClick={handleClick}>bar</div>
            <div className='accordion__content'>buzz</div>
        </div>
    </div>
);

function handleClick(event) {
    const panel = event.target.closest('.accordion__panel');
    
    panel.classList.toggle('accordion__panel--active');
}
```

...this is a pretty clean solution using just vanilla JavaScript and the JSX syntax, with BEM as a naming convention. If we were to adopt this approach in a large scale project, we would probably want some sort of tool to allow the code to be more DRY. The above could ideally be written as something like (if using the BEM convention of having Blocks and Elements):

> This is idealistic pseudo-code and will not work

```jsx
const Accordion = () => (
    <Block name='accordion'>
        <Element name='panel'>
            <Element name='title' onClick={handleClick}>foo</Element>
            <Element name='content'>fizz</Element>
        </Element>

        <Element name='panel'>
            <Element name='title' onClick={handleClick}>bar</Element>
            <Element name='content'>buzz</Element>
        </Element>
    </Block>
);

function handleClick(event) {
    const panel = event.target.parent('panel');
    
    panel.modifier.toggle('active');
}
```

...rather than working with class names, we instead work with abstract Blocks, Components, and Modifiers. This is better for scalability and maintainability.

### Synergy Solution

> Visit the [Synergy Framework Project](#TODO)

Synergy uses a slightly different convention to BEM (instead of Blocks and Elements there are Modules and Components), though adheres to the same philosophy, and can effectively achieve the same as the above pseudo-code with:

```jsx
const Accordion = () => (
    <Module name='accordion'>
        <Component name='panel'>
            <Component name='title' onClick={handleClick}>foo</Component>
            <Component name='content'>fizz</Component>
        </Component>

        <Component name='panel'>
            <Component name='title' onClick={handleClick}>bar</Component>
            <Component name='content'>buzz</Component>
        </Component>
    </Module>
);

function handleClick(event) {
    const panel = event.target.parent('panel');
    
    panel.modifier.toggle('active');
}
```

## Conclusion

By viewing each UI element (such as an accordion) as an abstract module built up of components, it allows for the creation of tools that can easily render, style and interact with DOM elements without using any React State/Lifecycle methods, allowing both your store and your source code to be cleaner and more concise.

* The DOM-rendering library for Synergy is [Lucid](https://github.com/One-Nexus/Lucid)
* The DOM-styling library for Synergy is [Polymorph](https://github.com/One-Nexus/Polymorph) (JavaScript)/[Cell](https://github.com/One-Nexus/Cell) (Sass)
* The DOM-interaction library for Synergy is [sQuery](https://github.com/One-Nexus/sQuery)