# Runtime symbol index

[Return to the deep dive](https://github.com/LeEz1219/HouseRunner/wiki/01-Source-Code-Deep-Dive)

Open a chapter and select a file. Each linked type or signature jumps to its definition in the release source. Inline signatures include their enclosing scope for searching. Overloads have separate rows. Where a definition is out of line, its qualified name appears in the implementation file.

| Chapter | Named types | Function definitions |
|---|---:|---:|
| [Runtime, input and sessions](https://github.com/LeEz1219/HouseRunner/wiki/reference-01-Runtime) | 19 | 152 |
| [Physics and combat](https://github.com/LeEz1219/HouseRunner/wiki/reference-02-Physics-and-combat) | 29 | 105 |
| [Wildlife, Director and navigation](https://github.com/LeEz1219/HouseRunner/wiki/reference-03-Wildlife) | 17 | 104 |
| [Heroes, rigs and animation](https://github.com/LeEz1219/HouseRunner/wiki/reference-04-Heroes) | 12 | 100 |
| [Graphics and mesh banks](https://github.com/LeEz1219/HouseRunner/wiki/reference-05-Graphics) | 21 | 45 |
| [Interface and menus](https://github.com/LeEz1219/HouseRunner/wiki/reference-06-Interface) | 4 | 111 |
| [Audio and adaptive music](https://github.com/LeEz1219/HouseRunner/wiki/reference-07-Audio) | 24 | 84 |
| **Total** | **126** | **701** |

Coverage includes the C++ implementation under [src](https://github.com/LeEz1219/HouseRunner/tree/main/src), including private helpers, inline operators, templates, constructors and destructors. Counts are by definition in the source, across conditional branches. Enumerations and local named structs count as types. Forward declarations, imported API declarations, anonymous payloads, lambdas, macro expansions and repeated declarations do not get their own rows. Function signatures omit initializer lists and bodies. Examples and design rationale live in the [source guide](https://github.com/LeEz1219/HouseRunner/wiki/01-Source-Code-Deep-Dive). See [the shader guide](https://github.com/LeEz1219/HouseRunner/wiki/reference-08-Shaders) for the GPU code.

---

[Wiki home](https://github.com/LeEz1219/HouseRunner/wiki/Home) · [Source page](https://github.com/LeEz1219/HouseRunner/blob/main/docs/reference/README.md)
