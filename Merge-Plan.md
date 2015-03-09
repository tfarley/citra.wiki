### OpenGL Hardware Renderer
## Basic implementation
* OpenGL maintains one framebuffer
* Triangles are sent to either Software or OpenGL renderer
* OpenGL renders into its framebuffer and commits/reloads from 3ds memory color/depth buffers at critical points (swapbuffers/memfill/copy/...)
* OpenGL maintains cache of textures, added when new framebuffer texture address is accessed, deleted when dma transfer or flushdata touches it