Welcome to the AEM Tools wiki. My name is [Radosław Wesołowski](http://reggie-7.pl/), I work as a [BE AEM freelance developer](https://www.linkedin.com/in/wesolowskiradoslaw/). Throughout my career I've developed some tools that proved useful in the projects I took part in. The one here is aimed at preserving them for myself and, being open source, might be helpful to the community, who knows, maybe it solves some issues for you too. In case it does - please [let me know](http://reggie-7.pl/main/contact/), I'll be pleased to know I could help.

***

The installation should be straightforward if you have experience with AEM via maven workflow. It was developed and tested on 6.3 without any additional hotfixes or service packs. Just remember to have the [Adobe stuff](http://helpx.adobe.com/experience-manager/kb/SetUpTheAdobeMavenRepository.html) in settings.xml (check out [README](https://github.com/reggie7/aem-tools/blob/master/README.md) in case of doubt).
Once the code is installed to localhost - you can browse the sample pages from both [/content/enigmatic](http://localhost:4502/sites.html/content/enigmatic) branch and from [/content/mobirise](http://localhost:4502/sites.html/content/mobirise) one.

The [first](http://localhost:4502/sites.html/content/enigmatic) part is very raw and its purpose is to show the minimal setup of features presented without additional flamboyances that come with the fully featured corporate website equipped with fancy designs and lots of custom front-end code. All of the core code is there as well.

The [second](http://localhost:4502/sites.html/content/mobirise) piece is quite the opposite. It's much closer to a real life scenario usage of the features. It's definitely not a production ready project in there yet, but still it should hopefully be quite close to such state. The front end comes from [Mobirise's](https://mobirise.com/) Free HTML Bootstrap templates: [One Page](https://mobirise.com/bootstrap-template/one-page.html) and [Blog Demo](https://mobirise.com/bootstrap-template/blog.html). The ones linked might differ from the version used by me since they've updated their examples.

# Features
Here are some of the features that can't be explained with a single line paragraph:
* [[Custom parsys|Enigmatic-parsys-and-ComplexComponent.java]]
* [[Complex components authoring|Complex-multi-layered-components-authoring]]

## Message Styles
I've been involved with quite some AEM projects in my career already and what stroke me was the fact that none of them (besides my extremely short encounter with [Cognifide](https://www.cognifide.com/)) has used any visual distinction for warnings/messages/errors presented to the authors while editing pages. The authoring info would simply vanish within the page. And the solution is sooo simple... In [aem-tools](/reggie7/aem-tools) I'm presenting most of the styling inside [/content/enigmatic](http://localhost:4502/editor.html/content/enigmatic.html) sample content page. The classes are defined in [messages](/reggie7/aem-tools/tree/master/ui.apps/src/main/content/jcr_root/etc/designs/enigmatic/clientlib-author/messages) clientlib.