Focus mode is the simplest special mode developed in [AEM Tools](/reggie7/aem-tools). Initially its purpose was aimed at providing a better authoring of component pools.

So the story goes like this. We have some shared pool pages that allow editors to create and configure reusable components. Many of them can be placed in a single pool. Once these are ready they can be referenced from many other places (this whole idea was implemented before [content fragments](https://docs.adobe.com/docs/en/aem/6-3/author/page-authoring/content-fragments.html) were introduced). For author's convenience each reference component displayed a link to the pool from which the referenced component came from. But as the pools were getting bigger this link was not helpful enough.

That's where the focus mode came in handy. It's initial purpose was exactly this - to strip the page from non-essential content and simply present the component in question:

[![focus mode video](http://reggie-7.pl/resources/aem/focus-mode-video.jpg)](https://youtu.be/vdFUT2oJEzQ)

The simplest example from the video is [enigmatic/focusable](http://localhost:4502/editor.html/content/enigmatic/focusable.html). The focusable component can be found at [enigmatic/test/focusable](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable). [cq:editConfig](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/_cq_editConfig.xml) defines the custom action config for focus toggle button which comes from [complex.js](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/clientlib/js/complex.js) clientlib. [focusable.html](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focusable.html) defines what the regular view renders and [focus.html](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focusable.html) drives the selector inside the focus mode.

Another raw example is a [pool](http://localhost:4502/cf#/content/enigmatic/pool.html) and [reference](http://localhost:4502/cf#/content/enigmatic/reference.html) tandem. [Poolable](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/poolable) resources are rendered in the [reference](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/reference) component. The latter is also displaying a [focus link](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/author/focus) which is aimed at the author.

The most complex example is definitely the [table](http://localhost:4502/cf#/content/enigmatic/table.html). Focus is used there as a part of editing process. Focus enters the first layer of nested special modes and allows editing header dialog and rows parsys. Further editing capabilities are presented via second layer nested [[expand mode|expand-mode]]. These allow editing contents of the cells.

# Under the hood
All of the above relies heavily on the custom [parsys](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) that is used throughout the whole project instead of the [built-in one](http://localhost:4502/crx/de/index.jsp#/libs/wcm/foundation/components/parsys). It extends [foundation/components/parsys](http://localhost:4502/crx/de/index.jsp#/libs/foundation/components/parsys) and overrides the main script, but what is actually important here is the fact that we can add custom selectors to the original parsys. The script that makes all of the above functionality work is [parsys/focus.html](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html). It's using a core [Sling Model](https://sling.apache.org/documentation/bundles/models.html) java class [pl.enigmatic.aem.ComplexComponent](/reggie7/aem-tools/blob/zoom-author-mode/core/src/main/java/pl/enigmatic/aem/ComplexComponent.java). It's purpose is to describe the relation between the current resource (i.e. the one that is using the model in a script) and the target resource of the special mode (focus mode in this context). Thus it exposes the following properties:
* **target** - a String property that holds the JCR path to the resource that holds the focus currently (property comes from the URL parameter),
* **expand** - a boolean that answers the question: "Am I the target resource?". So if **expand** is _true_ it means that the **target** property is equal to the path of the current resource,
* **outer** - a boolean that answers the question: "Am I an ancestor of the **target** resource?". So if **outer** is _true_ it means that the current resource is somewhere directly on the path from the root to **target** resource,
* **inner** - a boolean that answers the question: "Am I a descendant of the **target** resource?". So if **inner** is _true_ it means that the **target** resource is somewhere directly on the path from the root to current resource,
* **unrelated** - a boolean that, if _true_ - means that the current resource is not the **target** resource (**expand** is _false_) and it is neither **outer** nor **inner** in relation to the **target**,
* **child** - a String that holds a path of the **target** resource relative to the current resource (if the latter is its ancestor, so basically when **outer** is _true_),
* **parent** - a boolean that answers the question: "Am I the parent of the **target** resource?".

Let's consider this resource tree example:

![complex java example](http://reggie-7.pl/resources/aem/complex_java.png)

and assume that we have **target="/content/enigmatic/table/jcr:content/content/table/rows/row_1"**. In this setup the following are the values of the above properties depending on the current resource **resource**:
* resource=**/content/enigmatic/table/jcr:content/content**:
    * expand = false
    * outer = true
    * inner = false
    * unrelated = false
    * child = "table"
    * parent = false
* resource=**/content/enigmatic/table/jcr:content/content/table/header**:
    * expand = false
    * outer = false
    * inner = false
    * unrelated = true
    * child = null
    * parent = false
* resource=**/content/enigmatic/table/jcr:content/content/table/rows**:
    * expand = false
    * outer = true
    * inner = false
    * unrelated = false
    * child = "row_1"
    * parent = true
* resource=**/content/enigmatic/table/jcr:content/content/table/rows/row_1**:
    * expand = true
    * outer = false
    * inner = false
    * unrelated = false
    * child = null
    * parent = false
* resource=**/content/enigmatic/table/jcr:content/content/table/rows/row_1/items**:
    * expand = false
    * outer = false
    * inner = true
    * unrelated = false
    * child = null
    * parent = false

Now when in focus mode [focus.html](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) of the [parsys](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) will be used instead of the selectors-free code. And the selector [script](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys/focus.html) does the following (using output from the [ComplexComponent](/reggie7/aem-tools/blob/zoom-author-mode/core/src/main/java/pl/enigmatic/aem/ComplexComponent.java)):
* displays author info, if the current parsys rendered is the direct parent of the **target** resource (**parent** is _true_),
* displays the direct **child** of the parsys if the child is an ancestor of the **target** resource (**outer** is _true_),
* displays all its children if the parsys is a descendant of the **target** resource (**inner** is _true_).

This will ensure to only show what is relevant in regards to the **target** resource passed as a parameter - just the way the video shows. Note that the described mechanism only covers content from paragraph systems of the page. Fixed resources need their own approach.

# Usage
The simplest way to use the focus functionality is by incorporating the [focus link](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/author/focus) the way it is showcased in the [reference](http://localhost:4502/cf#/content/enigmatic/reference.html) example. Then it would basically show the same component, but isolated from others.

For complex components one can use focus to show different views within author environment the way it works inside [focusable](http://localhost:4502/editor.html/content/enigmatic/focusable.html) example. The two things to do then for the developer are to appropriately configure [cq:editConfig](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/_cq_editConfig.xml) (to enable the editbar button) and add [focus](/reggie7/aem-tools/blob/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/focusable/focus.html) selector script.

Focus is nice for one level depth of complexity. At least that's the way it's showcased in the project. For even more complex components [[zoom mode|zoom-mode]] has more examples within [AEM Tools](/reggie7/aem-tools). To see how focus can be set up to work as a level of nested special modes please check [table example](/reggie7/aem-tools/tree/zoom-author-mode/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table).