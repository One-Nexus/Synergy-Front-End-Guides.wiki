## The Problem

There are fundamentally two types of CSS properties: properties that control layout and structure, and properties that control the cosmetic look and feel. Knowing how and when to recognise the difference can increase the scalability of your product.

Consider a UI element with just two CSS properties:

```css
.element {
    display: block;
    color: red;
}
```

The difference between these two properties may seem trivial (they're both just CSS right?), but changing one could render your app unusable, whereas changing the other cannot. How does this epiphany help us build better products? Once you realise that all CSS properties which account for layout and structure have *discrete* values, and that all CSS properties which account for the cosmetic look and feel have *continuous* values, it becomes clear that cosmetic properties are much more prone to variation.

When something can be separated into two distinct categories with one containing *safe* and *variation-prone* properties and the other containing *dangerous* and *variation-resistant* properties, it just *makes sense* to do so when many organisations are concerned with speed and reliability. This contamination of concerns with regards to layout vs cosmetic properties only serves to impede productivity - it's like keeping your soda and your bleach in the same cupboard just because they both happen to be "liquids".

## The Solution

Let's assume your project has some sort of UI modules folder with each module having a `styles.scss` file:
```
modules/
|    |- accordion/
|    |    |- styles.scss
```

It would just be too impractical (and too easy) to suggest something like:

```
modules/
|    |- accordion/
|    |    |- layout.scss
|    |    |- cosmetic.scss
```

...(though it's not really a terrible suggestion), but the better way to solve the issue introduces a new way of thinking, and that is to view cosmetic CSS properties of your UI module as *configuration*, and not code at all. After all, for cosmetic properties to convey meaning, you don't need inherent understanding of CSS (unlike layout properties); "color: red;" will mean something to anyone who speaks English; "display: block" will not. Again, this may seem like a trivial nuance that has no relevancy, but in practice it can ultimately lead to the difference between requiring a new release and not requiring one, given that cosmetic properties can directly correlate to business needs (you can imagine the business requesting something to be red in color, but never requesting something to be "display: block;").

So now that we're thinking about our cosmetic CSS properties as configuration instead of code, our project structure might now resemble:

```
modules/
|    |- accordion/
|    |    |- layout.scss
|    |    |- config.json
```

With JSON being a standard format for data. From a theory point of view this is great, but from a practice point of view it's next to pointless because Sass can't interpret JSON out-the-box, and JSON can't write to stylesheets. The technical "how-to" to achieve the goal set out by this article is somewhat out-of-scope; there would be a million different ways to achieve it technically, so the focus will continue to be on the theory. But just to throw it out there, all this theory is possible in practice using the [Synergy framework](#TODO) from One-Nexus.

## The Separation

So far we've just looked at two CSS properties (`display` and `color`), but it should be easy enough to place any CSS property into either the "layout" or "cosmetic" category without much dispute (...*much*...), given the rule of thumb that properties with continuous values = cosmetic and properties with discrete values = layout. 

There's actually [around 500 valid CSS properties](https://github.com/known-css/known-css-properties/blob/master/source/w3c.json), and the exact nature of whether or not the property should be considered "cosmetic" or "layout" related depends on the context in which it is used more than anything.

The main objective is actually to increase productivity by moving potentially configurable properties into configuration and separating them completely from layout properties - so the real question is "could this property be changed at any point to satisfy a business requirement". Consider whether a "non-technical" person could be given charge of changing the value of the property in question.

As a rough idea, here's how some common properties may often be separated:

###### Cosmetic Properties

###### Layout Properties

## Before/After Example