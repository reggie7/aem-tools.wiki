Focus mode is the simplest special mode developed in [AEM Tools](/reggie7/aem-tools). Initially its purpose was aimed at providing a better authoring of component pools.

So the story goes like this. We have some shared pool pages that allow editors to create and configure reusable components. Many of them can be placed in a single pool. Once these are ready they can be referenced from many other places (this whole idea was implemented before [content fragments](https://docs.adobe.com/docs/en/aem/6-3/author/page-authoring/content-fragments.html) were introduced). For author's convenience each reference component displayed a link to the pool from which the referenced component came from. But as the pools were getting bigger this link was not helpful enough.

That's where the focus mode came in handy. It's initial purpose was exactly this - to strip the page from non-essential content and simply present the component in question:

[![focus mode video](/reggie7/aem-tools/blob/master/images/focus-mode-video.jpg)](https://youtu.be/vdFUT2oJEzQ)

The simplest example from the video is [enigmatic/focusable](http://localhost:4502/editor.html/content/enigmatic/focusable.html). The focusable component can be found at [enigmatic/test/focusable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable). [cq:editConfig](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/_cq_editConfig.xml) defines the custom action config for focus toggle button which comes from [complex.js](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/clientlib/js/complex.js) clientlib. [focusable.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focusable.html) defines what the regular view renders and [focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focusable.html) drives the selector inside the focus mode.

Another raw example is a [pool](http://localhost:4502/cf#/content/enigmatic/pool.html) and [reference](http://localhost:4502/cf#/content/enigmatic/reference.html) tandem. [Poolable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/poolable) resources are rendered in the [reference](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/reference) component. The latter is also displaying a [focus link](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/author/focus) which is aimed at the author.

The most complex example is definitely the [table](http://localhost:4502/cf#/content/enigmatic/table.html). Focus is used there as a part of editing process. Focus enters the first layer of nested special modes and allows editing header dialog and rows parsys. Further editing capabilities are presented via second layer nested [[expand mode|expand-mode]]. These allow editing contents of the cells.

# Under the hood
All of the above relies heavily on the custom [[parsys|Enigmatic-parsys-and-ComplexComponent.java]] to which we can add custom selectors. The script that makes all of the above functionality work is [parsys/focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html). It's using a [[ComplexComponent|Enigmatic-parsys-and-ComplexComponent.java#complexcomponent]] model class. When in focus mode [focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) of the [parsys](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) will be used instead of the selectors-free code. And the selector [script](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) does the following (using output from the [[ComplexComponent|Enigmatic-parsys-and-ComplexComponent.java#complexcomponent]] **c**):
* displays author info, if the current parsys rendered is the direct parent of c.**target** resource (c.**parent** is _true_),
* displays c.**child** of the parsys if the child is an ancestor of c.**target** resource (c.**outer** is _true_),
* displays all its children if the parsys is a descendant of c.**target** resource (c.**inner** is _true_).

This will ensure to only show what is relevant in regards to the **target** resource passed as a parameter - just the way the video shows. Note that the described mechanism only covers content from paragraph systems of the page. Fixed resources need their own approach.

Up till this point it's basically the same as in the first part of [[zoom mode|zoom-mode#under-the-hood]]. The only difference is that here [focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) will display additional info before the focused component. That's because it was designed to work with all components, not only those that extend [complex](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex) base component (which [zoom](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/zoom.html) assumes).

# Usage
The simplest way to use the focus functionality is by incorporating the [focus link](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/author/focus) the way it is showcased in the [reference](http://localhost:4502/cf#/content/enigmatic/reference.html) example. This way we'd stay with the initial purpose of focus feature. The page that the link targets would basically show the same component, but isolated from others (provided the target component does not implement 'focus' selector).

For complex components one can use focus to show different views within author environment the way it works inside [focusable](http://localhost:4502/editor.html/content/enigmatic/focusable.html) example. The two things to do then for the developer are to
* appropriately configure [cq:editConfig](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/_cq_editConfig.xml) (to enable the editbar button),
* add custom [focus](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focus.html) selector script.

The latter would then need to render the component the way we need to show it focused - most likely with additional authoring options. A nice example is the [stage](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/blog/stage) component's [focus](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/blog/stage/focus.html) mode showcased in sample content's [blog](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/blog.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fblog%2Fjcr%3Acontent%2Fcontent%2Fstage) page. Another would be [slider](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/slider) of [home/lang](http://localhost:4502/editor.html/content/mobirise/enigmatic/en.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fjcr%3Acontent%2Fcontent%2Fslider) page (where we needed custom [item/focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/slider/item/focus.html) additionally).

Focus is nice for one level depth of complexity. At least that's the way it's mostly showcased in the project. For even more complex components [[zoom mode|Zoom-Mode#nesting-zoom-modes]] has more examples within [AEM Tools](/reggie7/aem-tools). To see how focus can be set up to work as a level of nested special modes please check [table example](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table) or the [slider](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/blog/slider) in the [blog](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/blog.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fblog%2Fjcr%3Acontent%2Fcontent%2Fslider) page.

## Scheme for containers

The most common (from my experience) usage comes from container-like complex components (like e.g. [slider](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/blog/slider) from [blog](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/blog.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fblog%2Fjcr%3Acontent%2Fcontent%2Fslider) page). Let's consider the schema below:

![schematic complex component](/reggie7/aem-tools/blob/master/images/complex_component.png)

The component consists of an arbitrary number of items and the end user will see them in a parsys unfriendly layout. What is more - the markup of the items does not need to necessarily fit AEM's parsys markup. But as AEM developers we'd like to make it authorable - and actually parsys is usually our tool of choice in such events (if not - [[it should be|Complex-multi-layered-components-authoring#solutions]]). So in focus mode (also in [[zoom|zoom-mode]] or [[expand|expand-mode]] modes) we would transform the layout to look like this:

![schematic complex component focused](/reggie7/aem-tools/blob/master/images/complex_component_parsys_wrapped_items.png)

What stands out is that:
* the layout is now much more parsys-friendly
* each single item is actually the complex container with one child inside
* arrows are skipped - representing all that is not necessarily needed for authoring

[parsys/focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) handles one part of our needs out of the box. But now we will need to handle the above transformation customized for each such component on its own. We'd do it like this:
* add **focus** action button to **cq:editConfig**,
* add **focus.html** to the complex container component and fill it with simplest code that includes appropriate raw parsys,
* add **focus.html** to the item component(s) to fill it with container's markup stripped out of useless stuff and replace the list of items by an include of current main script.

Let's say the container pseudo-markup looks like this:

    <ul class="container">
        <li>#include item_1</li>
        <li>#include item_2</li>
        <li>#include item_3</li>
        ...
    </ul>

Then the container's pseudo-**focus.html** would look like this:

    <div #include items></div>

and respectively for a single item's pseudo-**focus.html** we'd have:

    <ul class="container">
        <li #include item.html></li>
    </ul>

There are many examples for [[zoom mode|Zoom-Mode#usage]] that conform to the above schema, please check e.g. [gallery](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/gallery)'s sample [page](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/gallery.html) and [code](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/gallery/zoomed.html) (also for [item](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/gallery/item/zoom.html)). The same example shows how similar those two special modes are - you can [focus](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/gallery.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fgallery%2Fjcr%3Acontent%2Fcontent%2Fgallery) the same [page](http://localhost:4502/editor.html/content/mobirise/enigmatic/en/gallery.html) and [code](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/gallery/focus.html) (also for [item](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/gallery/item/focus.html)) is basically an include of the zoom parts.
The same applies to [slider]() - it has its own [focus](http://localhost:4502/editor.html/content/mobirise/enigmatic/en.focus.html?target=%2Fcontent%2Fmobirise%2Fenigmatic%2Fen%2Fjcr%3Acontent%2Fcontent%2Fslider) achieved with [focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/slider/focus.html) and [item/focus.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/mobirise/components/content/slider/item/focus.html). Obviously if one was to choose only one special mode - the include code would be replaced by what is actually included. Here we're just reusing the stuff that is the same (_DRY_).