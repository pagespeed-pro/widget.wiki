The Style.Tools widget provides access to two Critical CSS generator solutions.

1. A simple script inspired by [this snippet](https://gist.github.com/PaulKinlan/6284142).
2. An advanced generator based on PostCSS parser and inspired by [Penthouse.js](https://github.com/pocketjoso/penthouse).

## Simple mode

The simple Critical CSS generator is based on a snippet that was published by Paul Kinlan, head of Chrome webdeveloper relations team. The snippet uses a Chrome innovation called `getMatchedCSSRules` which was deprecated and has been removed since Chrome 63. 

https://gist.github.com/PaulKinlan/6284142

The simple generator was enhanced and supports other browsers via a polyfill. It enables to set the above the fold view port for Critical CSS calculation.

![Simple Critical CSS generator](https://github.com/style-tools/browser-widget/blob/master/images/simple-critical-css-generator.png)

The quality of the extracted Critical CSS is often not that well, but it can provide a good start base for expert CSS designers to manually write pixel perfect Critical CSS with the absolute minimum size.

## Professional generator


