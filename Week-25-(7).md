This week I began to tackle one of the few remaining problems of the interface: how having two distinct radii for the yellow and blue discs will affect the drawing and how the generator will get that input. I plan on having the inputs set in kivy with a very simple selector soon, but that is the easy part. The difficult part is generating the patterns. You see, the patterns with two distinct radii are very different from ones with the same ones. Often, patterns with one radius smaller than the other look like a long continuous thin ribbon being drawn:

![a pattern being drawn with two distinct radii](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/two_radii.jpg)

or as an incoherent spiky mess. The reason for this is simple: with equal radii, one has fluctuations going about an equally sized path, but with distinct radii, either the fluctuations will be small compared to the path (a ribbon) or disproportionately large (a spiky mess) depending on which one is small and which is large.

At this point, the program accurately predicts what distinct-radius patterns should look like, and therefore this issue is fully resolved.