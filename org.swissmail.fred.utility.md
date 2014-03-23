## LastN

This class is from performance investigation into a heavily multithreaded Java application which was difficult to profile because it was also heavily connected. There was another more useful one named TopN which I haven't re-implemented yet.

## FilteredCollection

This was given to me as a problem at an interview once: write a class which accepts an arbitrary collection and allows it to be filtered. The filter must be changeable at runtime. At the time I was supposed to do it in 10 minutes which is clearly insane, I'm writing this a good 2 1/2 years after said interview (which I passed btw but wish I hadn't with hindsight) so I am much more familier with the problem and it took me an hour or more.

At the time I remember thinking on the way home that the filter being changeable at runtime is a stupid requirement. If I had need of a filtering facility for collections I'd implement it as a factory method which returns the result of applying a filter to a collection as a new collection. But I wanted to solve the problem anyway.