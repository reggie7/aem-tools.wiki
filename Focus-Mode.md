Focus mode is the simplest special mode developed in AEM Tools. Initially its purpose was aimed at providing a better authoring of component pools.

So the story goes like this. We have some shared pool pages that allow editors to create and configure reusable components. Many of them can be placed in a single pool. Once these are ready they can be referenced from many other places (this whole idea was implemented before [content fragments](https://docs.adobe.com/docs/en/aem/6-3/author/page-authoring/content-fragments.html) were introduced). For author's convenience each reference component displayed a link to the pool from which the referenced component came from. But as the pools were getting bigger this link was not helpful enough.

That's where the focus mode came in handy. It's initial purpose was exactly this - to strip the page from non-essential content and simply present the component in question:

[![focus mode video](http://reggie-7.pl/resources/aem/focus-mode-video.jpg)](https://youtu.be/e9WnW2QM_bA)