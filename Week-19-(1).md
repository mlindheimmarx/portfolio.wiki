This week was Finals week, so I was only here on Monday, Tuesday, and Wednesday.

As of Tuesday, the code now communicates correctly with the motors. The issue was simple and needed relatively little to fix. However, now there is a much more confusing issue: the limit switches once again do not work correctly. If I modify the code to make them function rudimentarily, they do not go at the correct speeds, and begin to fail in increasingly strange ways. To fix this, I will need to learn about how to use the L registers well, which will be difficult given the issues with the Slush documentation.

I got in touch with Wade to find out how to fix this, as he did this last time while I was sick, but he has not responded yet.

Other than that, my only issue now is getting the programs to work together, which I will do with either `rpyc` or `subprocess`, although `subprocess` seems more like the correct way to go. I have spent my time since Tuesday reading the documentation for these tools and should be able to get them coherent within the next week or two.