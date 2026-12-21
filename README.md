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
| `lwjgl-3.1.6/*.so` | [LWJGL](https://github.com/LWJGL/lwjgl3) 3.1.6 | BSD-3-Clause | `liblwjgl32.so`, `liblwjgl_<module>32.so` (JNI) |
| `lwjgl-3.2.2/*.so` | [LWJGL](https://github.com/LWJGL/lwjgl3) 3.2.2 | BSD-3-Clause | `liblwjgl32.so`, `liblwjgl_<module>32.so` (JNI) |
| `freetype/libfreetype.so` | [FreeType](https://freetype.org) 2.14.1 | FTL or GPL-2.0-or-later | `libfreetype.so` |
| `lwjgl-3.3.2/*.so` | [LWJGL](https://github.com/LWJGL/lwjgl3) 3.3.2, with libffi 3.5.2 | BSD-3-Clause, libffi: MIT | `liblwjgl.so`, `liblwjgl_<module>.so` (JNI) |
| `lwjgl-3.4.1/*.so` | [LWJGL](https://github.com/LWJGL/lwjgl3) 3.4.1, with libffi 3.5.2 | BSD-3-Clause, libffi: MIT | `liblwjgl.so`, `liblwjgl_<module>.so` (JNI) |
| `rlawt/librlawt.so` | [rlawt](https://github.com/runelite/rlawt), commit `ecb6599`, with cheerpj-gl3 | BSD-2-Clause | a path that the application loads |

Each LWJGL 3 directory has the JNI libraries of the core (`liblwjgl`) and of the `opengl`, `stb`
and `tinyfd` modules. Use them with the official LWJGL jars of the same version, and map the JNI
libraries of the modules that the application uses. The `natives-linux` jars of LWJGL are not
needed: their libraries are for x86 Linux.

## How CheerpJ finds the libraries

The `libraries` option of `cheerpjInit` maps library names to files. Each value is a path in the
[CheerpJ file system](https://cheerpj.com/docs/guides/filesystem). Each key is the Linux file name
that the Java or native code asks for:

- `System.loadLibrary("<name>")` loads the entry `lib<name>.so`. CheerpJ looks it up before it
  searches `java.library.path`, so the library needs no file on the library path.
- `dlopen("<name>")` loads the entry `<name>`, for example `libGL.so.1`.
- Some loaders pass a bare `System.mapLibraryName` result to `dlopen` when they find no file with
  that name. LWJGL 3 opens GLFW and OpenAL Soft this way, as `libglfw.so` and `libopenal.so`.
- On 32-bit platforms, LWJGL 3.1 and 3.2 add `32` to the names of their libraries:
  `liblwjgl32.so`, `libglfw32.so`, and so on. WebAssembly is 32-bit.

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
	wasmGC: true,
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

## Example: LWJGL 3.1 and 3.2

LWJGL 3 opens GLFW, which opens `libX11.so.6`. LWJGL 3.1 and 3.2 add `32` to every name:

```js
const libs = '/app/wasm-libs/';
await cheerpjInit({
	version: 8,
	wasmGC: true,
	libraries: {
		'liblwjgl32.so': libs + 'lwjgl-3.2.2/liblwjgl32.so',
		'liblwjgl_opengl32.so': libs + 'lwjgl-3.2.2/liblwjgl_opengl32.so',
		'liblwjgl_stb32.so': libs + 'lwjgl-3.2.2/liblwjgl_stb32.so',
		'libglfw32.so': libs + 'glfw/libglfw.so',
		'libopenal32.so': libs + 'openal/libopenal.so',
		'libX11.so.6': libs + 'x11/libX11.so',
		'libGL.so.1': libs + 'gl3/libgl3.so'
	},
	enableX11: true
});
await cheerpjCreateDisplay(-1, -1, document.getElementById('display'));
```

For LWJGL 3.1.6, use the files of `lwjgl-3.1.6/`.

## Example: LWJGL 3.3 and 3.4

```js
const libs = '/app/wasm-libs/';
await cheerpjInit({
	version: 21,
	wasmGC: true,
	libraries: {
		'liblwjgl.so': libs + 'lwjgl-3.4.1/liblwjgl.so',
		'liblwjgl_opengl.so': libs + 'lwjgl-3.4.1/liblwjgl_opengl.so',
		'liblwjgl_stb.so': libs + 'lwjgl-3.4.1/liblwjgl_stb.so',
		'libglfw.so': libs + 'glfw/libglfw.so',
		'libopenal.so': libs + 'openal/libopenal.so',
		'libfreetype.so': libs + 'freetype/libfreetype.so',
		'libX11.so.6': libs + 'x11/libX11.so',
		'libGL.so.1': libs + 'gl3/libgl3.so'
	},
	enableX11: true
});
await cheerpjCreateDisplay(-1, -1, document.getElementById('display'));
```

For LWJGL 3.3.2, use the files of `lwjgl-3.3.2/`. LWJGL opens `libfreetype.so` by its bare name,
only if the application uses the FreeType bindings.

## rlawt

rlawt connects OpenGL to AWT windows. It loads the AWT native interface with
`System.loadLibrary("jawt")`, which CheerpJ provides. The application loads `librlawt.so` with
`System.load`, from a path that it chooses: the loader of rlawt reads it from the
`runelite.rlawtpath` system property. Set the property with the `javaProperties` option of
`cheerpjInit`, to the CheerpJ path of `rlawt/librlawt.so`.

`librlawt.so` includes cheerpj-gl3. Also map `libGL.so.1` to `gl3/libgl3.so` for the OpenGL
functions that the application loads through GLX.

## Applications

These libraries can be useful to run certain versions of Minecraft and of the RuneLite client for
Old School RuneScape. Tested versions: Minecraft 1.2.5 (LWJGL 2 and gl4es), 1.20.1 (LWJGL 3.2.2),
1.21.11 (LWJGL 3.3.2) and 26.2 (LWJGL 3.4.1), the last three with cheerpj-gl3, and RuneLite
1.13.8 (LWJGL 3.3.2 and rlawt).
