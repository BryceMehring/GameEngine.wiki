Windows Game Engine:

```
cmake -DCMAKE_TOOLCHAIN_FILE=/home/ubuntu/github/glfw/CMake/i686-w64-mingw32.cmake -DBUILD_EXAMPLES:bool=true -DBUILD_QUADTREE:bool=true -DBUILD_GUI:bool=true -DGLEW_INCLUDE_DIR=/home/ubuntu/github/glew-1.10.0/include -DGLFW_INCLUDE_DIR=/home/ubuntu/github/glfw/include -DGLM_INCLUDE_DIR=/home/ubuntu/github/glm -DSTB_IMAGE_INCLUDE_DIR=/home/ubuntu/github/stb_image -DGLFW_SHARED_LIBRARY=/home/ubuntu/github/glfw/src/glfw3.dll -DGLEW_STATIC_LIBRARY=/home/ubuntu/github/glew-1.10.0/lib/libglew32.a .
cpack
```
