Re: particles and smoke not visible

Hope this below helps :) 

Caching with Houdini:

In Procedural animations, each simulation pyro, particles or other are cached into the “geo” folder. This usually results on sizable  « .bgeo » sequences

After the file is shared, the other animator will have to cache  the Simulations on his own drive for them to appear. 

To cache: simply dive into the pyro, particles or smoke node. At the end of the network, there will be a output node.
Click on the node.

Check the Output file parameter, which controls where the sim files are written and the filename 

Click either Save to disk in background or Save to disk . I don’t recommend Save to disk (because it locks Houdini until caching is over)