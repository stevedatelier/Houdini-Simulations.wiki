Caching with Houdini:

<br/>

In procedural animation, each simulation such as, pyro, particles or other are cached into the “geo” folder. This usually results in sizable  «bgeo » sequences

After the file is shared, the other animator will have to cache  the simulations on his own drive for them to appear. 

<br/>

**To cache:** Simply dive into the pyro, particles or smoke output node (_usually colored black_). At the end of the network, there will be a output node. Click on the node.

Check the Output file parameter, which controls where the sim files are written and the [filename](https://www.sidefx.com/docs/houdini/render/expressions.html) 

Click either **Save to disk in background** or **Save to disk**. I don’t recommend **Save to disk** (_because it locks Houdini until caching is over_)