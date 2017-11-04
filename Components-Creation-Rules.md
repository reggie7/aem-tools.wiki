I will try to gather information on what I consider to be good practices regarding creating AEM components in the text below. This will not include strict Java development issues for the components, only AEM part itself.

# Keep properties close
Try to make all the labels, texts, images, etc. configurable inside the dialog(s) of the component. What the end user can see should live under **/content** as close as possible to the resource being rendered. As much as possible of the content should be a part of the resource itself.

Imagine you are about to create a navigation menu. It will gather some internal pages of the site. You can create e.g. a simple parsys based component that will contain references to those pages just like [here](https://github.com/reggie7/aem-tools/blob/master/ui.content/src/main/content/jcr_root/content/mobirise/enigmatic/en/.content.xml#L60).
Each item in the list can have its own resource type. In case you need a nested list of links that will pop up on mouse hover - just add a new component type (with a nested parsys for the second level links) that will allow you to do that.

I've seen an ugly approach where in the main navi each link entry came from a separate dedicated proxy page. Each link_i page contained a redirect property that later had to be used in order to render the link. There was a lot of indirection just to hold one property. In order to configure this small part of the app authors had to visit a couple of pages. And those had to be defined under a specific path - making the content editor obligated to know this setup.

### Pros
* direct access to the desired properties,
* easier to copy/package/activate content - everything is stored in the local context of the resource,
* avoids additional artificial components serving just as technical brigdes between the source content and target component.
### Cons
* when the resource structure grows bigger it might get hard to maintain, but then [[zoom mode|zoom-mode]] come at handy.