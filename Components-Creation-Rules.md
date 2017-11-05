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

# Store content in /content
Cloud Services are maintained by one group of users. [I18N](https://helpx.adobe.com/experience-manager/6-3/sites/developing/using/i18n.html) is maintained by a different group of users. Authors that create content usually do not have access to those other parts of the app/etc management. [CCs](https://helpx.adobe.com/experience-manager/6-3/sites/developing/using/extending-cloud-config.html) and i18n might sometimes seem like a time-saving solution, but in general it is not, their purposes are different. Use inherited properties for shared content instead. Labels, images, texts usually belong to underneath **/content**, not **/apps** (where i18n is stored) or **/etc** (where CCs are located).

Avoid using Cloud Services and i18n for content that the end user will see. I've seen AEM apps implementations where this rule was not obeyed. It just didn't seem right in the first place. It was simply wrong actually and was a result of lazy, convenience seeking approach. Some shared labels would end up in various cloud configs, others would be defined inside i18n and basically the whole thing becomes a mess.

A label for _Search_ does not belong to CCs. You can e.g. create a search component and force a resource named _search_ inside _jcr:content_ of the language/home page. Inside of other pages you will simply render the same resource by providing an absolute path.

Labels for button texts _OK_, _Continue_, _Cancel_ do not belong in i18n. I've seen a project full of it and it was a pain in the code-developing-fingers. You can simply allow the common labels to be defined inside the root page and then use the inherited page properties.

### Rules
* Use i18n for whatever an author will see, but the end user will not. i18n is the AEM application, not the customer website.
* Use CCs for whatever neither the author nor the end user will see directly. This is configuration, not content, for services that are external somehow. They are not content holders.

### Pros
* more direct access to the desired properties,
* authors define content and do not have to escalate such trivial things as label typo,
* CCs and i18n are used for what they were designed for.
### Cons
* you will need to develop proper ways to access common properties, which will take a little more time (but I've done it for you [[here|global-configs]] already).

For me it's yet another example of thinking out of the box that's gone wrong. There are interpretations that say **i18n** is allowed for simple labels. It's an indication that bad and ugly code is about to be developed... Run, just run.