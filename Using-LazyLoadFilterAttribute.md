The LazyLoadFilterAttribute can be used to decorate your MVC controller.

<div class="highlight highlight-source-cs"><pre>[<span class="pl-en">LazyLoadFilter</span>]
<span class="pl-k">public class</span> <span class="pl-en">MyController</span>
{ }</pre></div>

It serves two functions:

### 1. Add LazyLoad to all images
Using the LazyLoadFilter-attribute on your MVC-controller, you indicate that you want all rendered HTML to have their img-tags processed.

<div class="highlight highlight-source-cs"><pre>
 &lt;img src="image.png" /&gt;
</pre></div>

will become

<div class="highlight highlight-source-cs"><pre>
 &lt;img data-src="image.png" class="lazyload" /&gt;
</pre></div>

### 2. Add better performing formats depending on browser capabilities
All img-tags are replaced with picture-tags that have 2 sources: the original url, plus a second source, where we convert the image to WEBP at a slightly reduced quality (you'll never see the difference)

Here, we will be depending on ImageProcessor to convert the image on the fly to a different format. The first time this happens we'll take a (very small) performance hit, but afterwards it will be served from the cache.

Example:

<div class="highlight highlight-source-cs"><pre>
 &lt;img src="image.png" /&gt;
</pre></div>

will be modified to be

<div class="highlight highlight-source-cs"><pre>
&lt;picture&gt;
   &lt;source type="image/webp" src="image.png?format=webp&quality=70" /&gt;
   &lt;source src="image.png" /&gt;
&lt;/picture&gt;
</pre></div>