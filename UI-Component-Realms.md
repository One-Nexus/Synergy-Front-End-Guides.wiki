From the [Synergy Values](#TODO) guide it's been established that for maintainability, reusability and scalability a UI should be separated into ergonomic components/modules.

It's worth looking at how any given UI module may be constructed - if we're able to identify the highest level concerns common to all UI modules it will allow us to structure them in a way that helps achieve our goals of creating software that is maintainable and scalable by adopting a sensible separation of concerns.

In an *ideal* world any given module would be constructed of just a single file containing all code required for its functionality, and any time anything to do with the module needs updating, you would come to this single file to make a change. In practice however, the type of change made to a UI module may vary greatly in substance and value, from the way the module looks to the way it works. It's for this reason that it's typical to separate presentational code from logical code, and this paradigm still applies at a modular level, for the same reasons.

Within the context of a UI module, any *logic* is certain to be related to some sort of interaction (e.g. opening/closing an accordion). From the information so far, we can identify at least two realms: *presentation* and *logic* (or *styles* and *interactions*). Consider an `accordion` UI module that has separate files for its styles and its interactions; this may look something like:

```
|-- modules
|   |-- accordion
|   |   |-- interactions.js
|   |   |-- styles.scss
```

This type of structure has been used well for some time now, but in modern applications it's not enough for a complete module. In an ideal modular world, you would create a module, export it, and then import it elsewhere to consume without having to worry about its supporting assets (like styles and logic). Thus, a module needs a place to import the styles and logic and apply them to some interface. Synergy refers to this place as the "Interface Realm" (or a module's *interface*). In Synergy projects, this realm will typically be occupied by a `jsx` file exporting a React component that acts as the complete UI module ([view example](#TODO)).

This may now leave us with something like:

```
|-- modules
|   |-- accordion
|   |   |-- interactions.js
|   |   |-- interface.jsx
|   |   |-- styles.scss
```

In theory this is all that's needed, but in practice, and to achieve the goals laid out by the [Synergy Values](#TODO) guide, there needs to be some way for each realm to share certain properties relating to the module as a whole, such as the name of the module. Ideally, we would want to avoid hard coding any value that is used on the client more than once (i.e. the keyword `accordion` would need repeating in each realm, and if the name ever needed to be changed it would have to be done in 3 places). Thus, the final module realm, *configuration*, leaving the structure resembling:

```
|-- modules
|   |-- accordion
|   |   |-- interactions.js
|   |   |-- configuration.json
|   |   |-- interface.jsx
|   |   |-- styles.scss
```

Whilst thinking about modules as these separate realms is useful, it doesn't necessarily mean you have to let it dictate your module's structure exactly as above. An equal yet subtly different approach might be:

```
|-- modules
|   |-- accordion
|   |   |-- assets
|   |   |   |-- configuration.json
|   |   |   |-- interactions.js
|   |   |   |-- styles.scss
|   |   |-- accordion.jsx
```

...which for all intents and purposes is the same, but from an architectural point of view is noticeably different and conveys a slightly clearer intent.

This leaves us with the following realms which we consider a UI module to be constructed of:

* Configuration
* Styles
* Interactions
* Interface

We can combine this concept with another concept, and that is [separating cosmetic CSS properties from your styles](#TODO) and treating them as configuration, leaving the only remaining CSS properties being used for layout/positioning. This effectively allows us to re-think our `styles` realm as a `layout` realm, and gives more responsibility to the `configuration` realm:

```
|-- modules
|   |-- accordion
|   |   |-- assets
|   |   |   |-- configuration.json
|   |   |   |-- interactions.js
|   |   |   |-- layout.scss
|   |   |-- accordion.jsx
```

Which is the structure of a typical Synergy module. [Synergy](#TODO) is a framework for building UI modules that are separated into the realms discussed in this guide.