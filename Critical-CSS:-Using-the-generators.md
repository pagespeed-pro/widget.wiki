For best website performance, Google PageSpeed Insights [recommends](https://developers.google.com/speed/docs/insights/PrioritizeVisibleContent) inlining the critical (above-the-fold) CSS of a page directly into the HTML. This eliminates additional roundtrips and allows the browser to paint the above-fold experience to a user's screen sooner. This is especially of great impact on mobile devices.

Creating critical CSS has remained difficult. A professional tool named [Penthouse.js](https://github.com/pocketjoso/penthouse) has been the best solution. The tool [Critical](https://github.com/addyosmani/critical) made by a Google engineer uses Penthouse.js under the hood.

The 📐 Style.Tools editor provides access to two Critical CSS generator solutions.

1. A simple script inspired by [this snippet](https://gist.github.com/PaulKinlan/6284142).
2. An advanced generator based on PostCSS parser and inspired by [Penthouse.js](https://github.com/pocketjoso/penthouse).

The advanced Critical CSS generator provided by 📐 Style.Tools goes a few steps further than Penthouse.js. It uses PostCSS instead of [csstree](https://github.com/csstree/csstree) for improved CSS parsing capabilities and it is enhanced in many ways to provide a better quality result, for example by enabling to calculate the CSS based on multiple viewports to produce production ready Critical CSS with a single click.

## Simple mode

The simple Critical CSS generator is based on a snippet that was published by Paul Kinlan, head of Google Chrome webdeveloper relations team. The snippet uses a Chrome innovation called `getMatchedCSSRules` that was deprecated and has been removed since Chrome 63. 

https://gist.github.com/PaulKinlan/6284142

The simple generator uses an enhanced version of the script and supports other browsers via a [polyfill](https://github.com/ovaldi/getMatchedCSSRules). It enables to configure the above the fold view port for Critical CSS calculation.

![Simple Critical CSS generator](https://github.com/style-tools/browser-widget/blob/master/images/simple-critical-css-generator.png)

The quality of the extracted Critical CSS is often not that well, but it can provide a good start base for expert CSS designers to manually write pixel perfect Critical CSS with the absolute minimum size.

## Advanced mode

The professional generator is based on PostCSS parser and supports extracting Critical CSS for multiple viewports. The advantage of the solution compared to [Penthouse.js](https://github.com/pocketjoso/penthouse/) or [Critical](https://github.com/addyosmani/critical) is that it selectively supports async script injected stylesheets. That enables to create perfect quality Critical CSS with the minimum size - for all devices - with a single click.

![professional critical css](https://github.com/style-tools/browser-widget/blob/master/images/advanced-critical-css.png)

The professional generator provides several configuration options to fine tune the result. The configuration can be managed via a JSON editor.

### Options

| Option                         | Description     |
|--------------------------------|-----------------|
| `viewports`        | An array of viewports in string format `1600x1200` (width x height). |
| `forceInclude`     | An array of CSS selectors to forcefully include in the Critical CSS. |
| `forceRemove`      | An array of CSS selectors to forcefully exclude from the Critical CSS. |
| `propertiesToRemove` | An array of properties to remove. |
| `pseudoSelectorsToKeep` | An array of pseudo selectors to include in the Critical CSS. |
| `maxElementsToCheckPerSelector`   | A maximum amount of elements to check for above the fold visibility. This setting can impact the speed of the generator. |
| `maxEmbeddedBase64Length`   | The maximum size in bytes of Base64 encoded inline images to include in the Critical CSS. |
| `renderWaitTime`   | A time in milliseconds to wait before testing for above the fold visibility. This settings applies to view port change events such as `onresize`. |
| `strictParser`   | By default, the CSS is parsed using the fault tolerant [PostCSS Safe Parser](https://github.com/postcss/postcss-safe-parser) that automatically fixes syntax errors. This setting enables to use the strict parser. |

##### Example configuration

```json
{
  "viewports": [
    "360x640",
    "1300x900"
  ],
  "forceInclude": [
    "*",
    "*:before",
    "*:after",
    "html",
    "body"
  ],
  "forceRemove": [],
  "propertiesToRemove": [
    "/(.*)transition(.*)/i",
    "cursor",
    "pointer-events",
    "/(-webkit-)?tap-highlight-color/i",
    "/(.*)user-select/i"
  ],
  "pseudoSelectorsToKeep": [
    ":before",
    ":after",
    ":visited",
    ":first-varter",
    ":first-line"
  ],
  "maxElementsToCheckPerSelector": false,
  "maxEmbeddedBase64Length": 1000,
  "renderWaitTime": 100,
  "strictParser": false
}
```

# Extraction

You can select the option to download the extracted Critical CSS or to replace or append to the critical CSS `<style>` element. By default, the critical CSS `<style>` element is replaced to be further optimized via the editor.

![Extract button](https://github.com/style-tools/php-cms-connector/blob/master/images/critical-css-button.png)

# Optimizing the result

The Critical CSS generated by 📐 Style.Tools is pure and unfiltered and requires further optimization to achieve an optimal compression suitable for inlining.

Compared to [Penthouse.js](https://github.com/pocketjoso/penthouse) and [Critical](https://github.com/addyosmani/critical), the professional generator provided by 📐 Style.Tools does not apply some obvious compression techniques, and leaves it to other professional tools in order to potentially achieve a better result. No CSS goes missing without the control of the designer.

After clicking the **Extract Critical CSS** button the editor will be opened with the extracted critical CSS. The CSS comment provides basic statistics about the result. In the example for www.w3schools.com, the resulting critical CSS has a size of 28.31 kB, a reduction of 74.39% from the original CSS.

![Raw critical CSS result](https://github.com/style-tools/php-cms-connector/blob/master/images/critical-css-after-generation.png)

To further compress the result you can simply click on the `Optimize` button in the editor menu. As you can see in the image below, the optimization further reduced the size to 14.49 kB, a reduction of 51.04% from the raw Critical CSS.

![Critical CSS Result after Optimization](https://github.com/style-tools/php-cms-connector/blob/master/images/critical-css-result-after-optimize.png)

# Above the fold optimization

By comparing the Critical CSS View with the Original CSS View you can detect issues with the Critical CSS and optimize the critical CSS manually to achieve pixel perfect quality.

Once the Critical CSS has achieved a perfect quality, you can save the Critical CSS for inlining using the save button provided by a [CMS Connector](https://github.com/style-tools).

![Critical CSS Save Button](https://github.com/style-tools/php-cms-connector/blob/master/images/critical-css-save.png)

That's it. One of the available [CMS Connectors](https://github.com/style-tools) will take care of inlining. It's easy and efficient.
