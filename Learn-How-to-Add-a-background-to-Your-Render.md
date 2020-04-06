**To render the environment (find it in folder "video")**

<br/>

A. To Play background in **Viewport**
This is where you don't need a render you simply want to see what your animation will look like

1. Camera: make sure you are viewing your scene through the right camera _(Camera1)_
1. Go to the camera node and turn on background image

<img src="https://github.com/stevedatelier/Houdini-Simulations/blob/master/img/viewport_play.jpg" width="100%">.

<br/>

B. To Render

**Redshift Method:** (Use my render setups already in place)

1. The easiest way to add a background (video/image sequence) would be to render your geometry with a Matte (transparent background) 
1. Save your pass as ".exr" (always use "EXR"). Import your pass to Nuke or After effects
1. Merge your pass and background (video/image sequence) by simply adding on top

<img src="https://github.com/stevedatelier/Houdini-Simulations/blob/master/img/Compositing_with_After_effects_or_Nuke.jpg" width="100%">.

<br/>

Mantra Method:

1. Make sure you are in the right camera view. In camera settings, turn on background image
1. After the image sequence is loaded you can render
1. This method is not ideal, for it is best to add a background in Post with a compositing software

<br/>

Visualize the compositing method:

_Scroll down to_ "_Process section_", _visit_ [Project](https://stevedatelier.com/project/normandie-part-1)

<br/>
