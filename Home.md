Welcome to the Our.Umbraco.PageSpeed wiki!

## Pre-requisites
You will need to include [LazySizes](https://github.com/aFarkas/lazysizes) into your project.
How you can do that is descrived in the [README](https://github.com/aFarkas/lazysizes/blob/gh-pages/README.md). It also explains how to use it.

## So, why this package?
With LazySizes, you can lazyload all your images. All you need to do is convert src="image.jpg" to data-src="image.jpg" and add class="lazyload".
BUT, you can only control the code of your own components. What about rich-text fields where content editors can plug any picture they want?

## Version 1
* use the LazyLoadFilterAttribute to process all img-tags after your MVC controller has rendered the HTML.