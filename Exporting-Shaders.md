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

This is very important to do correctly. Uniforms are bits of information from your software environment that the shader needs to know about. Here are The Force uniforms, their description, and what you should send to them.

A lot of the Javascript nitty-gritty for these can be found in the paint() function around line 456 in this file [https://github.com/shawnlawson/The_Force/blob/gh-pages/js/openGL.js](https://github.com/shawnlawson/The_Force/blob/gh-pages/js/openGL.js)

## uniform vec2      resolution;

This is the pixel resolution of your render space. In The Force, this matches the FBO size it renders to. This may or may not also match your viewport, window, or screen size. The default in The Force is 1/2 the dimension of the browser content area. Then the rendered image is scaled up to fill the space. Use a vector2 or similar data type representing (width, height). 

## uniform float     time;

In Javascript this is taking Date.now() which gives the number of milliseconds since Jan 1, 1970; then subtracting the time the browser page was launched, so that numbers start at zero; and finally scaling the range down to seconds. Basically, if you pass what time it is in seconds with some decimal value then that's it.

## uniform float     channelTime[4];

If a movie was put in a texture channel I believe this might work. Can be Ignored. 

## uniform vec4      mouse;

A vector4 data type with (mouse x, mouse y, mouse click x, mouse click y). These are filled from the pixel position. Be aware that depending on your mouse tracking locally, you may need to invert mouse y. 

## uniform vec4      date;

Fancier date information in a vector4 data type, (year, month, day, seconds). Can be Ignored. 

## uniform vec3      channelResolution[4];

Resolution information for textures passed in as an array of vector3. Can be Ignored. 

## uniform vec4      bands;

A vector4 of the FFT frequency amplitudes. Any ranges can be used, the ranges I chose are listed in the [API](https://github.com/shawnlawson/The_Force/wiki/API) page.

## uniform vec4      bandsTime;

A vector4 of the time passed since each range had a high amplitude. Can be Ignored. 

## uniform sampler2D backbuffer;

This is a texture handle to the previously rendered frame. In The Force this is implemented with a ping-pong buffer technique. In a new host application this will be the hardest part to setup and will require the user to know their host application well enough to implement this. For example in TouchDesigner, I've used a Feedback TOP. 

# WebGL to GL

There are some differences in WebGL and GL syntax and compilation. If you're host application is not running this shader in a web page, Chromium instance, or other ... Electron, then some adjustments must me made. 

## GL 4

No gl_FragColor

```GLSL
void main () {
  gl_FragColor = vec4(1, 0, 0, 1);
}
```

Mut use "out"

```glsl
out vec4 fragColor;

void main(){
  fragColor = vec4(1, 0, 0, 1);
}
```


