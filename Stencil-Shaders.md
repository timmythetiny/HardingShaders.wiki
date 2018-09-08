![](https://imgur.com/V23heVp.png)

The Stencil Set and Stencil Get shaders allow you to mask effects in screen space.  In the example above, opacity of the standard shader on several objects is manipulated based on which side of the cube they are viewed through.  

The Stencil Set shader, when assigned to a surface, will render fully transparent.  It will also mark the ray with a stencil value, which can be accessed in a shader network using the Stencil Get shader.  If the ray has been previously marked with a given stencil value, Stencil Get will output white.  Otherwise, it will output black.  This can be used to feed any shader parameter of your choosing.  