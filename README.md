# CheerpJ Wasm libraries

Prebuilt native libraries for [CheerpJ](https://cheerpj.com), compiled to WebAssembly. Java
applications that need them run unmodified: CheerpJ loads each library as the native part of a
Java library (JNI), or as a system library that other native code opens with `dlopen`.

The libraries are open source, built from the unmodified upstream sources of each release. The
exception is cheerpj-gl3, a library by Leaning Technologies.

The binaries require **CheerpJ 5.1**. A different CheerpJ version may need different binaries.

## Files

| File | Library | License | Name in `libraries` |
| --- | --- | --- | --- |
| `lwjgl2/liblwjgl.so` | [LWJGL](https://github.com/LWJGL/lwjgl) 2.9.3 | BSD-3-Clause | `liblwjgl.so` (JNI) |
| `gl4es/libgl4es.so` | [gl4es](https://github.com/ptitSeb/gl4es) 1.1.6 | MIT | `libGL.so.1`: OpenGL 1.x/2.x and GLX |
| `gl3/libgl3.so` | cheerpj-gl3, by Leaning Technologies | See [cheerpj-gl3](#cheerpj-gl3) | `libGL.so.1`: OpenGL 3.3 core profile and GLX |
| `glfw/libglfw.so` | [GLFW](https://github.com/LWJGL-CI/glfw), LWJGL's fork, tag `LWJGL-3.4.3` | Zlib | `libglfw.so`, `libglfw32.so` |
| `openal/libopenal.so` | [OpenAL Soft](https://github.com/kcat/openal-soft) 1.24.3 | LGPL-2.1-or-later | `libopenal.so`, `libopenal32.so` |
| `x11/libX11.so` | [libX11](https://gitlab.freedesktop.org/xorg/lib/libx11) 1.8.10, with libxcb 1.17.0 and libXau 1.0.12 | MIT | `libX11.so.6` |

## How CheerpJ finds the libraries

The `libraries` option of `cheerpjInit` maps library names to files. Each value is a path in the
[CheerpJ file system](https://cheerpj.com/docs/guides/filesystem). Each key is the Linux file name
that the Java or native code asks for:

- `System.loadLibrary("<name>")` loads the entry `lib<name>.so`. CheerpJ looks it up before it
  searches `java.library.path`, so the library needs no file on the library path.
- `dlopen("<name>")` loads the entry `<name>`, for example `libGL.so.1`.
- Some loaders pass a bare `System.mapLibraryName` result to `dlopen` when they find no file with
  that name. LWJGL 3 opens GLFW and OpenAL Soft this way, as `libglfw.so` and `libopenal.so`.

The X11 emulation of CheerpJ (`enableX11: true`) is required, with a display created by
[`cheerpjCreateDisplay`](https://cheerpj.com/docs/reference/cheerpjCreateDisplay). OpenGL runs on
the OpenGL ES 2/3 implementation of CheerpJ, on top of WebGL.

## OpenGL

Two libraries implement `libGL.so.1`. Map it to the one that matches the OpenGL version the
application asks for:

- `gl4es/libgl4es.so`: OpenGL 1.x and 2.x, fixed-function pipeline included, and GLX. For
  applications that use the compatibility profile.
- `gl3/libgl3.so`: OpenGL 3.3 core profile and GLX, for applications that ask for a 3.2 or
  3.3 core profile context.

## Example: LWJGL 2

```js
await cheerpjInit({
	version: 8,
	libraries: {
		'liblwjgl.so': '/app/wasm-libs/lwjgl2/liblwjgl.so',
		'libGL.so.1': '/app/wasm-libs/gl4es/libgl4es.so'
	},
	enableX11: true
});
await cheerpjCreateDisplay(-1, -1, document.getElementById('display'));
await cheerpjRunMain(
	'com.example.Game',
	'/app/lwjgl-2.9.3.jar:/app/lwjgl_util-2.9.3.jar:/app/game.jar'
);
```

The jars are the official LWJGL 2.9.3 jars.
