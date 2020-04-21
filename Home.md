Welcome to the Our.Umbraco.PageSpeed wiki!

## Pre-requisites
### LazySizes
You will need to include [LazySizes](https://github.com/aFarkas/lazysizes) into your project.
How you can do that is described in their [README](https://github.com/aFarkas/lazysizes/blob/gh-pages/README.md), which also explains how to use it and provides samples.

### ImageProcessor and ImageProcessor.Plugins.WebP
The modified code relies on your backend knowing how to convert images to WebP , so besides the standard ImageProcessor, you'll also need ImageProcessor.Plugins.WebP

## So, why this package?
With LazySizes, you can lazyload all your images. All you need to do is convert src="image.jpg" to data-src="image.jpg" and add class="lazyload".
BUT, you can only control the code of your own components. What about rich-text fields where content editors can plug any picture they want?

## Capabilities
* use the [LazyLoadFilterAttribute](Using-LazyLoadFilterAttribute) to process all img-tags after your MVC controller has rendered the HTML.

## Version overview
* Use version 1.x for Umbraco 7
* Use Version 2.x for Umbraco 8

## Impact?
What's the impact on processing time when processing the HTML? --> [Impact](Impact)