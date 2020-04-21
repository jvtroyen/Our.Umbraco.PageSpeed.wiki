# What's the impact on processing time?
It's really negligible, around ~10-20ms.
I initially developed this for a project, where the homepage is around 400kb and contains 18 images. Not huge, but there's your reference.

Processing time was measured using Umbraco's mini-profiler and shown in the screenshot below. Processing the HTML with HtmlAgilityPack took 8.3ms.

![Rendering statistics](https://user-images.githubusercontent.com/6861380/79849135-5f100180-83c2-11ea-81dd-710d13bd1f2d.png)