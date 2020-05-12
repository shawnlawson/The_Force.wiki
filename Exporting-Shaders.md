# How to Export the Shader

It is possible to pull these shaders out for use in other software applications. The following will describe what to do to make that work. The Force does have some uniqueness in how it draws based on my personal needs to live-coding performance. Most are the result of needing a fix while performing on the road and probably uncommon for most.

All of the additional shader code is in the repository, [https://github.com/shawnlawson/The_Force/tree/gh-pages/shaders](https://github.com/shawnlawson/The_Force/tree/gh-pages/shaders)

For the technical, The Force is a two pass-draw. For the first pass, draw.vert and header.frag are used to draw the image to an FBO. The second pass uses the screen.vert and screen.frag for projection to surface/screen/wall image rotation, scaling, edge blending, and gamma correction. Image position and skew is handled in the projection mapping interface where quad corners can be specified. 

## The Basics

Add the contents of this file [https://github.com/shawnlawson/The_Force/blob/gh-pages/shaders/header.frag](https://github.com/shawnlawson/The_Force/blob/gh-pages/shaders/header.frag) to the top of a saved The Force shader in your editor of choice. 

## With Gamma Correction

...

## With Edge Blending or Frame Rotation

... 

# How to Connect Uniforms