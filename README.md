# stb_image

This is a clone of stb_image provided by [stb](https://github.com/nothings/stb/) and with cmake support.

All the credit goes to the original author of the stb libraries.

You could use the library through `FetchContent`:

```cmake
include(FetchContent)
FetchContent_Declare(
stb_image
GIT_REPOSITORY https://github.com/levinion/stb_image
GIT_TAG main
)
FetchContent_MakeAvailable(stb_image)
target_link_libraries(${NAME} PRIVATE stb_image)
```

