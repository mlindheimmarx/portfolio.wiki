This week, I have started to redesign the UI. My new intent for the UI is for it to be laid out generally like this:

![the UI to be created](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/intended_UI.png)

And I have started tracking it in the branch "redesign." Although this UI is informed by the previous codebase, it is generally intended to be cleaner, more consistent, and ideally less buggy than the main branch and the "UiRedesign" branches. The main issues I intend to fix in this branch are:

* currently, in other branches, negative motor speeds can throw off the whole thing, turning motors off and on and, most noticeably, making the central white turntable cease to function
* currently, in other branches, the UI is laggy and slow, with buttons taking about a quarter second to respond
* currently, in other branches, the UI's code is much more lengthy than I expect is needed.

So far I have created the main layout that I desire, but I am working on making it fully functional in controlling the disc speeds. I have run into only one large issue, and that is that I wish to grey out the buttons in the color of the discs that are not in motion, but the kivy documentation is extremely unclear as to how to select two colors that the button will shift between when pressed and unpressed. However, I have fixed that by using the color and background color attributes to put a grey shade over the button when it is not pressed.