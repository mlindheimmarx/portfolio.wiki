This week was the first week that I got my hands on the functioning machine. The first day, Monday, I did not have it yet, though, and since I did not have anything to do with the math until I got the machine, I observed the guitar project’s attempts to play popular music instead.

However, as soon as I got the machine, I was able to test out my predictions. Rather soon, I noticed the first issue: designs which should be stable in fact precess around the center of the paper. To this I had only a very hacky solution: I treated the gears as if they had a 5 to 5 to 49 speed ratio rather than a 5 to 5 to 50 ratio, because that seemed to fit the actual scenario better. Sure enough, this made the precession almost stop entirely.

The next issue was completely unrelated: the motors would only spin in one direction. Any attempt to set them spinning at a “negative speed” caused them to spin wildly and buggily, causing many errors. I had to edit the logic of the interface in order to have negative speeds reverse the direction of the spinning wheels rather than attempt to set the speed to two’s complement of the speed register in binary form.

This only took up Tuesday and part of Wednesday; these were not difficult problems. But the main issue which has been bothering me since then is that the predictions don’t usually match the designs perfectly.

The predictions have the same structure, the same base pattern; they have the same size and shape; but often there are a couple of very strange differences. The most common difference is that one goes through the center while the other does not. Usually I can fix this with careful setting of the speeds, initial angles, radii, and arm lengths, but sometimes I cannot, which makes me very confused. I believe that the issue is that my initial angle settings are off by some multiple of 90 degrees, but have not yet been able to fully test this hypothesis.

In general, however, the prediction is very accurate.

![a design that is drawn almost identically by the machine](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/pattern.png)

![a design that is drawn differently by the machine: the machine fills in the center](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/pattern2.png)