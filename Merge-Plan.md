## OpenGL Hardware Renderer
### 1. Divide by Zero Fix
* Implement epsilon check in shader interpreter to fix a bunch of graphical issues (in all renderers)

### 2. Graphics Backend INI setting
* A new string setting to choose between Software/OpenGL/D3D/... renderer
* A new string setting to choose between OpenGL/D3D/... displayer

### 3. Core Implementation
* OpenGL maintains one framebuffer
* Triangles are sent to either Software or OpenGL renderer
* OpenGL renders into its framebuffer and commits/reloads color/depth buffers from 3ds memory at critical points (swapbuffers/memfill/copy/...)
* OpenGL maintains cache of textures, added when new framebuffer texture address is accessed, deleted when dma transfer or flushdata touches it

### 4. GLSL Translator
* Translates PICA vertex shaders to GLSL at runtime, and uses them instead of current vertex shader interpreter
* Provides a -really good- performance boost
* Could pose integration issues if geometry shaders can't be emulated in hardware since it's dirty to get output of GLSL vertex shader

### 5. HD Rendering
* Maintain an OpenGL framebuffer for -each existing- 3ds framebuffer at enhanced resolution
* For commits/reloads, downscale/upscale the framebuffer to work as normal
* For commits to a screen framebuffer, also copy texture directly to OpenGL frontend screen texture, and circumvent the normal reload from framebuffer to that screen texture