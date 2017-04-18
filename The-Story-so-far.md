# The Story So Far

I have some [models](Models) trained (based on CSVM) and [feature rankings](2-way_rankings) calculated based on that training.  I am considering adding a feature indicating Auxilliary verb inspired by Echoes of Power - I think it might indicate past, future, hypothetical speaking, etc.

Using the ordering of the rankings, I have tried to see where to set a threshold.  First, I started at the least important feature, then added features to see where they start gaining in importance.  This ranking is [here](feature-addition).  I see an obvious jump in error for stance vs. none, but a more gradual decrease for strong vs. weak.  I have also done the addition in the opposite order - starting at the most important ranked feature, then adding until the least.  TODO: Pull this data.  

BUT, is this ordering accurate? 

I did a [pairwise comparison](pairwise-comparison) and found the pairs with the lowest error were NOT the top ranked features!  Greedily expanding this list.  I'm wondering if this is modeling feature interdependence, and if this is a good or bad thing.  

The ranked order list and the greedily built list can be two of the lists I compare.   