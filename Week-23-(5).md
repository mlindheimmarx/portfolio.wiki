As a first matter of business, I have concluded that I will never have to worry about a pen running out of ink in mid-drawing, as my test pen happily ran for several miles until it saturated the paper to the point where it tore the paper. In conclusion, by the time a pen will run out of ink in the middle of its first design, that will be the least of its problems.

More importantly, however, I have been making significant alterations to how the number of rotations necessary to complete the design is calculated. My first observation: once the yellow and blue wheel reach their initial position again, they have  completed a single "petal," which only needs to be copy-pasted around the design a certain number of times. I draw every petal concurrently to avoid repeated calculations where they are unnecessary. However, this means that I need to calculate how many petals are necessary to complete the design, and all formulas I have created have failed in some way.

The current hypothetical formula goes like this:

With the yellow disc having speed _x_, the blue disc having speed _y_, and the white disc having speed _z_

It should take lcm(1 / _x_, 1 / _y_) time units for a single petal to complete.

It will take 1 / _z_ time units for the white disc to complete a rotation.

Therefore, it will take 1 / (_z_ * lcm(1 / _x_, 1 / _y_)) petals to complete the design.

However, this fails where the white disc must complete more than one rotation. This will be fixed next week.