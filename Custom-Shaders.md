# Shaders

## How to create custom Shaders
First we'll need the proper `fsh` and `vsh` files in our module folder.<br>
In this example we'll be using the [Chroma Shaders](https://github.com/BiscuitDevelopment/SkyblockAddons/blob/main/src/main/resources/assets/skyblockaddons/shaders/program/chroma_screen.fsh) that SBA uses.

### chroma2d.fsh:
```glsl
#version 120

uniform float chromaSize;
uniform float timeOffset;
uniform float saturation;

varying vec4 outColor;

float rgb2b(vec3 rgb) {
    return max(max(rgb.r, rgb.g), rgb.b);
}

vec3 hsb2rgb_smooth(vec3 c) {
    vec3 rgb = clamp(abs(mod(c.x * 6.0 + vec3(0.0, 4.0, 2.0), 6.0) - 3.0) - 1.0, 0.0, 1.0);
	rgb = rgb * rgb * (3.0 - 2.0 * rgb); // Cubic smoothing
	return c.z * mix(vec3(1.0), rgb, c.y);
}

void main() {
    // The hue takes in account the position, chroma settings, and time
	float hue = mod(((gl_FragCoord.x - gl_FragCoord.y) / chromaSize) - timeOffset, 1.0);

	// Set the color to use the new hue & original saturation/value/alpha values
	gl_FragColor = vec4(hsb2rgb_smooth(vec3(hue, saturation, rgb2b(outColor.rgb))), outColor.a);
}
```

### chroma2d.vsh:
```glsl
#version 120

varying vec4 outColor;

void main() {
    gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;

    // Pass the color & texture coords to the fragment shader
    outColor = gl_Color;
}
```

## Base Program
Now we can create a class for our shader.<br>
Inside this class's constructor we create our Shader program<br>
```js
// Read the files with "FileLib" and our module's name.
// In this case the shaders files are inside a folder called "shaders"
// so we add that to the path to read
this.shader = new Shader(
    FileLib.read("MyModuleName", "shaders/chroma2d.vsh"),
    FileLib.read("MyModuleName", "shaders/chroma2d.fsh")
)
```

After this we can start defining the Uniforms that our shader program requires.<br>
For example this `chroma2d` shader requires 3 uniforms, so we define them with their proper type like this<br>
```js
this.sizeUniform = new FloatUniform(this.shader.getUniformLoc("chromaSize"))
this.timeUniform = new FloatUniform(this.shader.getUniformLoc("timeOffset"))
this.saturationUniform = new FloatUniform(this.shader.getUniformLoc("saturation"))
```

We can also define the `totalTicks` since this Shader requires them<br>
```js
this.totalTicks = 0
register("tick", () => {
    // Increase [totalTicks] count
    this.totalTicks++
})
```

## Implementation
Now we can implement our first function that will use the shader.<br>

### Binding
On every render call we need to bind the shader<br>
```js
this.shader.bind()
```

### Unbinding
After we're done rendering we can now unbind the shader (THIS IS IMPORTANT)<br>
```js
this.shader.unbind()
```

### Post-Binding
We also need to set the value of our uniforms so the shaders know what to do<br>
```js
this.sizeUniform.setValue(
    30 * (Renderer.screen.getWidth() / 100)
)
// [Tessellator.getPartialTicks()] is provided by Akutz so we do not need
// to do any extra work for it
this.timeUniform.setValue(
    (this.totalTicks + Tessellator.getPartialTicks()) * (6 / 360)
)
this.saturationUniform.setValue(0.75)
```

### Post-Uniforms
After all the uniforms are set up, we now need to do rendering.<br>
In this case we'll be rendering a Chroma Rectangle<br>
```js
// [Renderer.drawRect] Once again this is provided by Akutz
// so we can just call it and it'll work
Renderer.drawRect(x, y, width, height)

// Here's when we should unbind the shader!
this.shader.unbind()
```

### Deleting Shaders
The shader api also provides a `delete` method.<br>
This method should be used whenever you want to free the shader from the GPU memory.<br>
```js
this.shader.delete()
```

## Wrapping Things Up
Knowing all of this we can now look at the full code.<br>
```js
// This can also be in a different file and you just export the class.

const chromaShader = new class ChromaShader {
    constructor() {
        // Set up shader
        this.shader = new Shader(
            FileLib.read("MyModuleName", "shaders/chroma2d.vsh"),
            FileLib.read("MyModuleName", "shaders/chroma2d.fsh")
        )
        // Set up uniforms
        this.sizeUniform = new FloatUniform(this.shader.getUniformLoc("chromaSize"))
        this.timeUniform = new FloatUniform(this.shader.getUniformLoc("timeOffset"))
        this.saturationUniform = new FloatUniform(this.shader.getUniformLoc("saturation"))

        // Total ticks is required by the calculation for time offset
        this.totalTicks = 0
        register("tick", () => {
            this.totalTicks++
        })
    }

    drawRect(x, y, width, height) {
        // Bind the shader
        this.shader.bind()

        // Set uniforms' values
        this.sizeUniform.setValue(
            30 * (Renderer.screen.getWidth() / 100)
        )
        this.timeUniform.setValue(
            (this.totalTicks + Tessellator.getPartialTicks()) * (6 / 360)
        )
        this.saturationUniform.setValue(0.75)

        // Draw the normal rectangle
        Renderer.drawRect(x, y, width, height)

        // Unbind the shader
        this.shader.unbind()
    }

    unload() {
        // Delete the shader from GPU memory
        this.shader.delete()
    }
}

register("renderOverlay", () => {
    if (!World.isLoaded()) return

    // Draw a rectangle with chroma shader enabled
    chromaShader.drawRect(50, 50, 100, 50)
})
```

Although this is not the way SBA intended to use this shader it should give you an idea of how they work