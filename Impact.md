# What's the impact on processing time?
It's really negligible.
I initially developed this for a project, where the homepage is around 400kb and contains 18 images.
Processing time was measured using Umbraco's mini-profiler and shown in the screenshot below.

You can see processing the HTML with HtmlAgilityPack took 10.6ms.
If you show trivial calls, you'll notice that we're processing every partial view and other calls as well. I'll be eliminiating this in the next version, but - suffice to say - 3ms more or less isn't our biggest problem when the site is slow.

![Rendering statistics](https://user-images.githubusercontent.com/6861380/79845369-3afdf180-83bd-11ea-9b42-51b023cb91f2.png)