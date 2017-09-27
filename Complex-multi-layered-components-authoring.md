Once in a while during CQ/AEM app development you need to create a very complex component. This might mean a lot of options that simply do not fit nicely into one dialog. And even as they finally do - the amount of settings is overwhelming and hard to grasp for an author at first sight (and then - at the second, the third... - also).

Other times - it might be yet another non-trivial element of a frontend puzzle that is packed and dense already, but you still need to overlay it with e.g. paragraph system. With the increasing amount of editing related elements the page becomes hard to read and custom author mode clientlibs tweaks start to interfere with the publish CSS and JS of the page itself, causing mess and making life of frontend developers in the project miserable. I'm going to take on this general case and suggest a solution.


# Case study

Let's examine some concrete examples. I've come across them and have also struggled with some custom author mode solutions already in place. As these were causing new issues (apart from creating a hard to read author interface and not being intuitive) - I had to come up with something new. At least for me back then it was new. You can easily skip this part if you already understand the issue posed above.

## Example 1: Carousel slider

![Sample Carousel Slider](http://weppot.com/wp-content/uploads/2013/09/top11sliders_bannerRotatorSlider_screenshot-1024x556.jpg)
Quite common component with different variations needed in most corporate websites within some general pages like homepage, products list, news list, etc. There is some scripting involved of course to make the images slide, maybe a tricky CSS styling. Such component causes a discrepancy between author mode and final publish view. On one hand we have this densely packed view of many elements that share the same piece of viewport in the publish mode. But on the other - we would like it also to be configurable for the author, so basically we need to break this packing - we need to separate individual elements.

The single images (or whatever content an individual element represents) might come from the local page resource i.e. be authorable in the current page. This situation presents some challenges. In a simple case we can use a dialog widget for building image gallery, but for complex cases (complex individual components and/or of more than one type) a better solution is to use a paragraph system to build the list.

## Example 2: Complex dropdown navigation menu

![Expanded menu panel](http://reggie-7.pl/wp-content/uploads/2014/10/cg-architect-mega-menu.jpg)
Another common component for content rich brand websites. A complex popup menu with lots of hidden panels that show up upon hovering with the mouse pointer. The content of hidden panels can be anything actually. You can imagine adding custom column layouts with separately designed paragraph systems for each of them. And every column might contain different components - both custom configured in place, e.g. a set of custom links.

Now imagine integrating this kind of component nicely within a rich already end user frontend interface tangled with AEM markup and scripting. It can become hell. Is there a solution that improves both the developer and author experience?