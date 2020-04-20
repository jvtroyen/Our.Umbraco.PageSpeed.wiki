The LazyLoadFilterAttribute can be used to decorate your MVC controller.

It serves two functions

### 1. Add LazyLoad to all images
Using the LazyLoadFilter-attribute on your MVC-controller, you indicate that you want all rendered HTML to have their img-tags processed.

`<img src="image.png" />`

will become

`<img data-src="image.png" class="lazyload" />`

### 2. Add better performing formats depending on browser capabilities
All img-tags are replaced img-tags will be replaced with picture-tags that have 2 sources: the original url, plus a second source, where we convert the image to WEBP at a slightly reduced quality (you'll never see the difference)

Here, we will be depending on ImageProcessor to convert the image on the fly to a different format. The first time this happens we'll take a (very small) performance hit, but afterwards it will be served from the cache.

Example:

`<img src="image.png" />`

will be modified to be

`<picture>`
  `<source type="image/webp" src="image.png?format=webp&quality=70" />`
  `<source src="image.png" />`
`</picture>`