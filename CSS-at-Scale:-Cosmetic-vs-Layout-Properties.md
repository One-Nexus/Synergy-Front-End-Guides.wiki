## The Problem

There are fundamentally two types of CSS properties: properties that control layout/structure/functionality, and properties that control the cosmetic look and feel. Knowing how and when to recognise the difference can increase the scalability of your product and the productivity of your team. Many business requirements can be satisfied by modifying only properties which are considered to be `cosmetic` (think branding); given the nature of this concern it makes sense to separate it. 

So often CSS properties are slapped into production without proper consideration which is why it's difficult to achieve a maintainable and scalable CSS codebase. It would be too impractical to comment on/document every single CSS property within a UI module to explain its purpose, but with a sensible separation of properties they can be managed and maintained much more easily, allowing for a more "self documented" CSS codebase.

Consider a UI element with just two CSS properties:

```css
.element {
    display: block;
    color: red;
}
```

The difference between these two properties may seem trivial (they're both just CSS right?), but changing one could render your app unusable, whereas changing the other cannot. How does this epiphany help us build better products? Once you realise that all CSS properties which account for layout and structure have *discrete* values, and that all CSS properties which account for the cosmetic look and feel have *continuous* values, it becomes clear that cosmetic properties are much more prone to variation.

When something can be separated into two distinct categories with one containing *safe* and *variation-prone* properties and the other containing *dangerous* and *variation-resistant* properties, it just *makes sense* to do so when many organisations are concerned with speed and reliability. This contamination of concerns with regards to layout vs cosmetic properties only serves to impede productivity at scale - it's like keeping your soda and your bleach in the same cupboard just because they both happen to be "liquids".

## The Solution

Let's assume your project has some sort of UI modules folder with each module having a `styles.scss` file:

```
modules/
|    |-- accordion/
|    |    |-- styles.scss
```

It would just be too impractical (and too easy) to suggest something like:

```
modules/
|    |-- accordion/
|    |    |-- layout.scss
|    |    |-- cosmetic.scss
```

...(though it's not really a terrible suggestion), but the better way to solve the issue introduces a new way of thinking, and that is to view cosmetic CSS properties of your UI module as *configuration*, instead of code. After all, for cosmetic properties to convey meaning, you don't need inherent understanding of CSS (unlike layout properties); "color: red;" will mean something to anyone who speaks English; "display: block" will not. Again, this may seem like a trivial nuance that has no relevancy, but in practice it can ultimately lead to the difference between requiring a new release and not requiring one, given that cosmetic properties can directly correlate to business needs (you can imagine the business requesting something to be red in color, but never for  something to be "display: block;").

So now that we're thinking about our cosmetic CSS properties as configuration instead of code, our project structure might now resemble:

```
modules/
|    |-- accordion/
|    |    |-- config.json
|    |    |-- layout.scss
```

...with JSON being a standard format for data. From a theory point of view this is great, but from a practice point of view it isn't much use because Sass can't interpret JSON out-the-box, and JSON can't write to stylesheets. The technical "how-to" to achieve the goal set out by this article is somewhat out-of-scope; there would be a million different ways to achieve it technically, so the focus will continue to be on the theory. But just to throw it out there, all this theory is possible in practice using the [Synergy framework](#TODO) from One-Nexus.

## The Separation

So far we've just looked at two CSS properties (`display` and `color`), but it should be easy enough to place any CSS property into either the "layout" or "cosmetic" category without much dispute (...*much*...), given the rule of thumb that properties with continuous values = cosmetic and properties with discrete values = layout. 

There's actually [around 500 valid CSS properties](https://github.com/known-css/known-css-properties/blob/master/source/w3c.json), and the exact nature of whether or not the property should be considered "cosmetic" or "layout" related depends on the context in which it is used more than anything.

The main objective is actually to increase productivity by moving potentially configurable properties into configuration and separating them completely from properties that are unlikely to change frequently, or never - so the real question is "is this property likely ever going to be changed more than once?" or even "could this property be changed at any point to directly satisfy some business requirement?". Consider whether a "non-technical" person could be given charge of changing the value of the property in question, and whether or not changing the value could break the product.

As a rough idea, here's how some common properties may often be separated:

#### Cosmetic Properties

* Color
* Background-color
* Background-image
* Border-radius
* Fill
* Font-family
* Font-size
* Font-style
* Font-weight

#### Layout Properties

* Box-sizing
* Clear
* Display
* Flex
* Float
* Overflow
* Position
* Vertical-align

#### Controversial Properties

###### Height/Width

It's 50/50 whether the use of `height` or `width` could be considered a `layout` property or a `cosmetic` property; it totally depends on the context. After all, the business could certainly say something like "make the logo bigger", and rather than making a code change you could instead modify some configuration to increase the size of the logo. But then you must consider questions like "could increasing the size of the logo somehow break the layout? In which case should we allow the size to be configurable in the first place?" - and the answer to these questions depends on factors that would be unique to each project.

###### Padding/Margin

`padding` and `margin` are tricky properties to categorise; whilst their values are continuous, their purpose is often layout-related, and in other cases their values are likely standardised within your design-system and hence unlikely to be configurable at a modular-level. That being said, it's totally plausible that you might use the same module in two different themes except one theme requires the padding to be slightly larger; in which case having the `padding` property as a configurable value for the module makes sense.

###### Top/Bottom/Left/Right

The `top`, `bottom`, `left` and `right` properties are often used for layout purposes, e.g. to vertically center something you can do:

```css
.vertical-center {
    position: relative;
    top: 50%;
    transform: translateY(-50%);
}
```

...here, it wouldn't make sense to ever change the value of `top`, despite the value being continuous. More often than not it's likely that these properties should be considered `layout` properties and not `cosmetic`, given the nature of how they are used.

## Before/After Example

Let's take a look at some source code before and after adopting this philosophy, taking an `accordion` module as the example.

> This examples implements various [One-Nexus tools](https://github.com/One-Nexus)

For context, the markup for the accordion module that we will be styling is:

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

### Before

```
modules/
|    |-- accordion/
|    |    |-- styles.scss
```

###### modules/accordion/styles.scss

```scss
@mixin accordion() {
    @include module('accordion') {
        @include component('panel') {
            @include modifier('active') {
                @include component('title') {
                    background: #2E3882;
                    border-color: #2E3882;
                    color: white;
                }
                @include component('content') {
                    display: block;
                }
            }
        }

        @include component('title') {
            display: block;
            cursor: pointer;
            background: transparent;
            color: #444444;
            border: 1px solid rgba(black, 0.15);
            padding: 1em;
            transition: 0.4s;

            &:hover {
                background: #384BC9;
                border-color: #384BC9;
                color: white;
            }
        }

        @include component('content') {
            display: none;
            background: white;
            color: #444444;
            border: 1px solid rgba(black, 0.15);
            padding: 1.5em;
        }
    }       
}
```

### After

```
modules/
|    |-- accordion/
|    |    |-- config.json
|    |    |-- layout.scss
```

###### modules/accordion/layout.scss

```scss
@import 'assets/config.json';

@mixin accordion($custom: ()) {
    $config: config($accordion, $custom);

    @include module('accordion') {
        @include component('panel') {
            @include modifier('active') {
                @include component('content') {
                    display: block;
                }
            }
        }

        @include component('title') {
            cursor: pointer;
        }

        @include component('content') {
            display: none;
        }
    }       
}
```

Without the cosmetic properties contaminating the file, there are now approximately 85% less properties to worry about, and the remaining properties are much more easy to decipher. This is important because it's this remaining 15% which has the potential to break the application.

Having now moved the configurable properties into their own file, this may now look something like:

###### modules/accordion/config.json

```js
{
    "accordion": {
        "panel": {
            "-active": {
                "_title": {
                    "background": "#2E3882",
                    "border-color": "#2E3882",
                    "color": "white"
                }
            }
        },
        "title": {
            "background": "transparent",
            "color": "#444444",
            "border": "1px solid rgba(black, 0.15)",
            "padding": "1em",
            "transition": "0.4s",
            ":hover": {
                "background": "#384BC9",
                "border-color": "#384BC9",
                "color": "white"
            }
        },
        "content": {
            "background": "white",
            "color": "#444444",
            "border": "1px solid rgba(black, 0.15)",
            "padding": "1.5em"
        }
    }
}
```

To be clear about one thing: this is not "CSS-in-JSON". Even if you can technically prove it to be the case, the way of thinking to arrive at that conclusion misses the point of our goal. What we have is configuration whose properties happen to correspond to valid CSS properties; the fact of which is taken advantage of by the tools we are using to automatically generate the CSS for the corresponding properties.

If the concept still doesn't make sense (or it still seems to be CSS-in-JSON), consider the same concept with the configuration keys slightly re-worded, and without the magic aspect of the JSON properties creating CSS. This might leave you with something like:

```js
{
    "accordion": {
        "panel-color": "red",
        ...
    }
}
```

Now in `accordion.scss` you might have something like:

```scss
@import 'assets/config.json';

@mixin accordion($custom: ()) {
    $config: config($accordion, $custom);

    @include module('accordion') {
        @include component('panel') {
            color: map-get($config, 'panel-color');
            ...
        }

        ...
        
    }
}
```

Which satisfies the goal of being able to make the value configurable (good for the business!), but still leaves the source code contaminated (bad for scalability!). For all intents and purposes (from a configuration point of view), this:

```js
{
    "accordion": {
        "panel-color": "red",
        ...
    }
}
```

...is really no different to this:

```js
{
    "accordion": {
        "panel": {
            "color": "red",
            ...
        },
        ...
    }
}
```

...so what this philosophy allows for in theory is a product whose source code can be kept smaller, cleaner and more concise, whose configuration can be used to generate cosmetic CSS.

## Conclusion

By treating CSS properties as two distinct categories (cosmetic and layout), you can leverage certain benefits that can ultimately lead to an increase in productivity, as outlined by the article. Doing so only really makes sense at scale and if you have the right tools to handle the benefits leveraged.

In summary, the main practical benefits to this theory include:

* Reduce size of source code
* Improve clarity of source code
* Allow cosmetic updates to be more efficiently handled
* Improve overall how CSS is used in your product by drawing more attention to individual properties

...which all contribute to the common goals of software development such as scalability and maintainability.