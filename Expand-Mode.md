After [[zoom|Zoom-mode]] and [[focus|Focus-mode]] the last special mode is [expand](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand) described here. The concept for it came well before those other two and differs from them significantly. On one hand it does not need to extend [parsys](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) with new selectors, but on the other - it's a little entangled on its own...

I've introduced two examples for it within [AEM Tools](/reggie7/aem-tools). One can be checked in the [video](https://youtu.be/vdFUT2oJEzQ?t=2m34s) made for [[focus mode|Focus-mode]] and shows how they work in tandem in a [table](http://localhost:4502/cf#/content/enigmatic/table.focus.html?target=%252Fcontent%252Fenigmatic%252Ftable%252Fjcr%253Acontent%252Fcontent%252Ftable) page. The simplest possible case is showcased via raw [expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) component in an [example](http://localhost:4502/cf#/content/enigmatic/expandable.html) page. Note that both of them work under [cf#](http://localhost:4502/cf#) - it's not a coincidence since in AEM 6.3 [editor.html](http://localhost:4502/editor.html) does not allow the main ingredient expand requires.

# Under the hood
The idea is actually quite simple on the surface. Let's say we have a _cq:Page_ node in our repository under the path [**/content/enigmatic/expandable**](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable). Underneath the page exists our complex component [**/content/enigmatic/expandable/jcr:content/content/expandable**](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content/expandable). We can edit our page from within [**/content/enigmatic/expandable**._html_](http://localhost:4502/cf#/content/enigmatic/expandable.html) rendering. But why not edit our component visually from a similar rendering maybe as well then: [**/content/enigmatic/expandable/jcr:content/content/expandable**._html_](http://localhost:4502/cf#/content/enigmatic/expandable/jcr:content/content/expandable.html) somehow? How can we achieve that? Unfortunately the setup is not that straightforward and needs a couple of tricks. What is easy to use for the user is also usually complicated under the hood...

Let's examine the structure on the [expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) example:
* An author opens a page [/content/enigmatic/expandable](http://localhost:4502/cf#/content/enigmatic/expandable.html),
* The page gets rendered as a resource of type [enigmatic/pages/content](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/pages/content) by the usual [renderer](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/pages/base/base.html),
* [content.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/pages/base/content.html) includes a [parsys](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) named [content](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content) which contains a resource of type [enigmatic/test/expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) named [expandable](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content/expandable),
* The resource [/content/enigmatic/expandable/jcr:content/content/expandable](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content/expandable) gets rendered by the usual [renderer](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expandable.html),
* The file [expandable.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expandable.html) contains the final look of our component from the publish perspective,
* The [context](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/_cq_editConfig.xml) menu of our [component](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) contains a custom **Expand** button. A click on the button redirects to the independent expand edit page: [/content/enigmatic/expandable/jcr:content/content/expandable.expand.html](http://localhost:4502/cf#/content/enigmatic/expandable/jcr:content/content/expandable.expand.html).

So basically we have this kind of structure:

![regular expandable](/reggie7/aem-tools/blob/master/images/expandable_regular.png)

That was actually quite straightforward. We establish an example content structure and from non-statdard operations - only introduce a new button which simply moves us to a different URL. What happens next then? That's the heart of the solution:
* The browser opens a URL: [/content/enigmatic/expandable/jcr:content/content/expandable.expand.html](http://localhost:4502/cf#/content/enigmatic/expandable/jcr:content/content/expandable.expand.html),
* That is not a page though! It is a simple [nt:unstructured](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content/expandable) resource of type [enigmatic/test/expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable). But there is an additional selector here to consider: **expand**. After examination we conclude that AEM renders output using file [enigmatic/foundation/complex/expand/expand.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/expand.html),
* The file [expand.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/expand.html) only includes the current page, but forces it to be rendered as [enigmatic/foundation/complex/expand/page](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/page). It is a custom page component that [extends](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/page/.content.xml) [enigmatic/pages/base](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/pages/base) and [overrides](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/page/main.html) the file [main.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/pages/base/main.html),
* The script [main.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex/expand/page/main.html) includes [/content/enigmatic/expandable/jcr:content/content/expandable](http://localhost:4502/crx/de/index.jsp#/content/enigmatic/expandable/jcr%3Acontent/content/expandable) forcing it to be rendered as [enigmatic/test/expandable/expand/author](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expand/author),
* We can finally find our author-only and author-friendly rendering in the file [enigmatic/test/expandable/expand/author/author.html](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expand/author/author.html),
* Additionally - there is a **Collapse** button within the component expanded page that allows us to go back to the source page itself.

The structure changed like this now:

![expanded expandable](/reggie7/aem-tools/blob/master/images/expandable_expanded.png)

# Usage
Once the above is in place the usage scenario is actually not that difficult. The [expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) component needed the following:
* an entry in [cq:editConfig](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/_cq_editConfig.xml) to add the button,
* an [expand/author](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expand/author) subcomponent directly under [enigmatic/test/expandable](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable) with the author [script](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/expandable/expand/author/author.html).

The [table](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table)'s [row](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row) needed:
* [cq:editConfig](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row/_cq_editConfig.xml)
* the authoring [script](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row/expand/author/author.html),
* an entry inside [designs](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/etc/designs/enigmatic/_jcr_content/page/.content.xml).

Since the [header](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/header) [extends](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/header/.content.xml) the [row](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row) - its [expand/author](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/header/expand/author) also [extends](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/header/expand/author/.content.xml) its [row](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row)'s [counterpart](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/test/table/row/expand/author). But the [designs](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/etc/designs/enigmatic/_jcr_content/page/.content.xml#L9) are separate anyway.

Note that the designs [file](/reggie7/aem-tools/blob/master/ui.apps/src/main/content/jcr_root/etc/designs/enigmatic/_jcr_content/page/.content.xml) is different compared to what a normal authoring mode would provide. The difference is obviously an addition of the following intermediate xml elements:

	<page jcr:primaryType="nt:unstructured">
		<author jcr:primaryType="nt:unstructured">...</author>
	</page>

Unfortunately that's an inevitable consequence of the double proxy approach described above.

## Rule of thumb
So to summarize - these would be the steps to introduce expand mode to a new component:
* make it extend [complex](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/complex),
* configure **Expand** button in **cq:editConfig**,
* create an authoring component in the location **expand/author** relative to your component (it's important to keep it this way exactly),
* modify **designs** to incorporate intermediate **page/author** _nt:unstructured_ nodes directly under the one corresponding to your component.

# Remarks
There are some drawbacks of this approach unfortunately.
* It will not work for [Touch UI](https://docs.adobe.com/docs/en/aem/6-3/develop/the-basics/touch-ui-concepts.html) currently since [editor.html](http://localhost:4502/editor.html) renders _cq:Page_ resources only... Check for [yourself](http://localhost:4502/editor.html/content/enigmatic/expandable/jcr:content/content/expandable.expand.html) - any resource will produce an [empty](http://localhost:4502/editor.html/content/enigmatic/expandable/jcr:content/content/expandable.expand.html) page. 
* Designs get extra nodes that will affect the search paths for placing the components based on them - I've noticed a slight decrease in performance in [Classic UI](https://docs.adobe.com/docs/en/aem/6-3/author/classicui.html) sometimes.