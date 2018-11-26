Week 10:

This week I was quite sick and could only come in on Thursday, but still got a lot of work done at home: as a result, this week I will have a more nebulous entry.

This week, the machine was being moved to San Diego; when it comes back, I will be able to test my prediction software for the first time. Since I could not help with the machine and I believe all of my math to be correct, I spent my time making small optimizations in the code. I will summarize them here.

* I changed the number of points drawn per petal from 100,000 to 10,000. Of course this will make patterns with very large petals look more angular, but until I write a predictive algorithm for that, lowering the points is the best solution.
* I raised the resolution back from HD to 4K. This was not an optimization per se, but since it has no detriment to the speed of the program, a higher resolution is nice for close inspection.
* I automated the speed translation. The speeds of the yellow and blue discs are now automatically divided by five and the white disc by fifty. Again, not an optimization, but rather a simplification of the interfacing between my code and the existing code.
* I reverted my pen tip location calculation from the mess that I made of it last week to a previous state. Instead of a very bulky trigonometric calculation, now it is a quite elegant and short calculation. Once more, I don’t think this changed the function, it just made the code more readable.
* Finally, I fixed the `rotate` function to make an elegant matrix calculation to speed up the multi-petal drawing that I implemented last week.

![the new rotation function for coordinates](https://raw.githubusercontent.com/mlindheimmarx/portfolio/master/images/rotate.png)