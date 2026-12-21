# CheerpJ Wasm libraries

Prebuilt native libraries for [CheerpJ](https://cheerpj.com), compiled to WebAssembly. Java
applications that need them run unmodified: CheerpJ loads each library as the native part of a
Java library (JNI), or as a system library that other native code opens with `dlopen`.

The libraries are open source, built from the unmodified upstream sources of each release.

The binaries require **CheerpJ 5.1**. A different CheerpJ version may need different binaries.

## Files

| File | Library | License | Name in `libraries` |
| --- | --- | --- | --- |
| `lwjgl2/liblwjgl.so` | [LWJGL](https://github.com/LWJGL/lwjgl) 2.9.3 | BSD-3-Clause | `liblwjgl.so` (JNI) |
| `gl4es/libgl4es.so` | [gl4es](https://github.com/ptitSeb/gl4es) 1.1.6 | MIT | `libGL.so.1`: OpenGL 1.x/2.x and GLX |

## How CheerpJ finds the libraries

The `libraries` option of `cheerpjInit` maps library names to files. Each value is a path in the
[CheerpJ file system](https://cheerpj.com/docs/guides/filesystem). Each key is the Linux file name
that the Java or native code asks for:

- `System.loadLibrary("<name>")` loads the entry `lib<name>.so`. CheerpJ looks it up before it
  searches `java.library.path`, so the library needs no file on the library path.
- `dlopen("<name>")` loads the entry `<name>`, for example `libGL.so.1`.

The X11 emulation of CheerpJ (`enableX11: true`) is required, with a display created by
[`cheerpjCreateDisplay`](https://cheerpj.com/docs/reference/cheerpjCreateDisplay). OpenGL runs on
the OpenGL ES 2/3 implementation of CheerpJ, on top of WebGL.

## OpenGL

`gl4es/libgl4es.so` implements OpenGL 1.x and 2.x, fixed-function pipeline included, and GLX. Map
`libGL.so.1` to it. OpenGL 3 and higher core profiles are not supported.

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
