Many features rely heavily on the custom [parsys](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/apps/enigmatic/foundation/parsys) that is used throughout the whole project instead of the [built-in one](http://localhost:4502/crx/de/index.jsp#/libs/wcm/foundation/components/parsys). It extends [foundation/components/parsys](http://localhost:4502/crx/de/index.jsp#/libs/foundation/components/parsys) and overrides the main script, but what is actually important here is the fact that we can add custom selectors to the original parsys.

# ComplexComponent
Some of the parsys' selector scripts are using a core [Sling Model](https://sling.apache.org/documentation/bundles/models.html) java class [pl.enigmatic.aem.ComplexComponent](/reggie7/aem-tools/blob/master/core/src/main/java/pl/enigmatic/aem/ComplexComponent.java). It's purpose is to describe the relation between the current resource (i.e. the one that is using the model in a script) and the target resource of a [[special mode|Complex-multi-layered-components-authoring]]. Thus it exposes the following properties:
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