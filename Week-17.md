This week I continued work on the redesign and, at the very end of the week, began to work on moving my work to the new image. My largest issue at this point is not drawing the patterns or integrating the image into the UI, but rather how the UI can control the image.

Ideally, the protocol will end up working something like this:

![intended action sequence](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/action_sequence.png)

However, I am not sure entirely how to do this process of token sending and receiving. However, I want all buttons to lock when the start token is sent, but I worry that if it takes too long that that may be problematic. I intend to add a timer so that if for some reason the generation takes too long, the partial result will be shown and the buttons will unlock, an alternative "complete" token.

Regarding other matters, my new image is not causing me any issues yet. All the files have been successfully moved over. However, kivy runs much slower on this image than on the last, for no particular reason.