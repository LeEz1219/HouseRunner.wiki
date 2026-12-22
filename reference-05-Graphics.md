# Graphics and mesh banks

[Source guide](https://github.com/LeEz1219/HouseRunner/wiki/01-Source-Code-Deep-Dive) · [All systems](https://github.com/LeEz1219/HouseRunner/wiki/reference-index)

[render.hpp](#renderhpp) · [render.cpp](#rendercpp) · [showcase.cpp](#showcasecpp) · [fauna_render.cpp](#fauna_rendercpp) · [horror_render.hpp](#horror_renderhpp) · [horror_render.cpp](#horror_rendercpp)

## render.hpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp)

**[`struct File`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L11)**

A scoped binary file handle for trusted runtime asset readers.

| Definition | Role |
|---|---|
| [`explicit File::File(std::string path)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L13) | Open the requested asset in binary mode and report the offending path on failure. |
| [`File::~File()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L16) | Close the stream when leaving scope. |
| [`template<class T>void File::read(T* p,size_t n=1)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L17) | Require a complete typed read of the requested element count. |

**[`struct Four`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L21)**

Three floats plus one scalar packed for vec4 uniforms and buffer data.

**[`struct Program`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L22)**

GL program handle with shader loading and uniform helpers.

| Definition | Role |
|---|---|
| [`void Program::use()const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L26) | Bind this program for drawing. |
| [`int Program::loc(const char* s)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L27) | Look up a uniform by name on the linked program. |
| [`void Program::set(const char*s,int v)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L28) | Set an integer or texture unit. |
| [`void Program::set(const char*s,float v)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L29) | Set a scalar float. |
| [`void Program::set(const char*s,float a,float b)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L30) | Set a float pair such as viewport dimensions. |
| [`void Program::set(const char*s,V v)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L31) | Upload a color or direction as three floats. |
| [`void Program::set(const char*s,const Four& v)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L32) | Upload a packed four-component uniform. |
| [`void Program::mat(const char*s,V x,V y,V z)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L33) | Supply the three basis columns as a 3×3 matrix. |
| [`void Program::bind(const char*s,U tex,int slot)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L34) | Activate a texture slot, bind a 2D texture and point the sampler at it. |

**[`struct Target`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L43)**

Framebuffer dimensions and up to two colors plus depth, resized as a unit.

**[`struct Batch`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L49)**

One indexed draw range and its signed sort distance.

**[`struct Detail`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L50)**

Three detail levels each with opaque and blended draw ranges.

**[`struct Instances`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L51)**

Shared base geometry and a streamed per-instance buffer.

**[`struct FaunaDraw`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L59)**

Simulation-to-render packet with species, clip, phase, size, yaw, feet and tilt.

**[`struct FaunaMesh`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L60)**

GPU animal data plus per-clip bounds and contact samples for shadow placement.

**[`struct FaunaMesh::Box`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L61)**

An articulated part’s envelope across the samples of a clip.

**[`struct Renderer`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.hpp#L69)**

Owns loaded geometry, programs, framebuffers, history and per-frame submission lists.

## render.cpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp)

| Definition | Role |
|---|---|
| [`ClipControl clipControl()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L20) | Discover optional zero-to-one clip control only on supporting drivers. |
| [`void checkGl(const char* step)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L31) | Surface the current GL error with a caller-provided stage name. |
| [`void reportGl(const char* step)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L35) | Log each kind of GL error once during live play without stopping the game. |
| [`bool Renderer::canPrepass()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L47) | Report whether the driver has the clip control that the depth pre-pass needs. |
| [`void Program::load(const char* vert,const char* frag,const char* define)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L48) | Compile and link a shader pair with an optional fragment symbol, enabling the fragment-depth fallback when necessary. |
| [`U vao()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L69) | Allocate and bind a vertex array. |
| [`U buffer(U type,std::ptrdiff_t size,const void*ptr,U usage)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L70) | Allocate a buffer of pointer-sized byte length and upload optional data. |
| [`void attr(int id,int n,U type,bool normal,int stride,int offset,int div)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L73) | Specify vertex layout and optional instance advancement rate. |
| [`static U tex(int w,int h,U depth,bool smooth,const B* pixels=nullptr,bool repeat=false)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L78) | Create color or depth storage and configure filtering, wrapping and mipmaps. |
| [`U image(const char* name,bool repeat)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L87) | Validate a packed RGBA texture’s dimensions and upload the payload. |
| [`void Target::resize(int width,int height,bool full)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L92) | Reallocate attachments when dimensions change and check framebuffer completeness. |
| [`void Target::use()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L104) | Bind the target and match the viewport to its dimensions. |
| [`void Instances::init(bool cube,bool low)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L105) | Create a cube or tessellated sphere and configure the 64-byte instance stream. |
| [`void Instances::draw(const vector<Instance>& data)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L127) | Upload the current instances and submit a single indexed instanced draw. |
| [`void Renderer::init()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L134) | Load programs, textures and apartment streams, separating CPU collision from render LODs. |

**[`struct Meta`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L145)**

Each 36-byte room entry describes flags, assembly, vertex count and six draw counts.

**[`struct Vertex`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L146)**

A 28-byte apartment vertex packs position, normal, material, UV and baked lighting.

| Definition | Role |
|---|---|
| [`void Renderer::render(const Camera& cam,const Beast& animal,const Damage& damage,bool grounded,int mode,float t,int width,int height,Target* outputFrame)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/render.cpp#L185) | Select projection, lighting and LODs, submit geometry and composite temporal, glow and post passes. |

## showcase.cpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/showcase.cpp)

| Definition | Role |
|---|---|
| [`void Renderer::portrait(const Beast& actor,int model,float yaw,int width,int height,bool floating)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/showcase.cpp#L6) | Render a fitted hero studio image for the title or browser, optionally showing the collision sphere. |

## fauna_render.cpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp)

**[`struct Vertex`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L12)**

Position, normal, color and rigid joint index for one wildlife vertex.

**[`struct Transform`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L13)**

An imported affine transform represented by three packed rows.

| Definition | Role |
|---|---|
| [`V Transform::operator()(V p)const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L15) | Apply that affine map to a local vertex. |

**[`struct JointPose`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L23)**

A rotation and dual displacement encoded as two vec4 texels.

| Definition | Role |
|---|---|
| [`explicit JointPose::JointPose(const Transform& t)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L25) | Convert an imported rigid transform to a dual quaternion with a stable low-trace branch. |

**[`struct PoseFrame`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L50)**

Adjacent animation sample indices and interpolation fraction.

| Definition | Role |
|---|---|
| [`explicit PoseFrame::PoseFrame(const FaunaDraw& d)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L53) | Wrap a normalized clip phase across sixteen poses. |
| [`void pose(const Program& s,const FaunaDraw& d)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L62) | Build feet-relative yaw and climb tilt uniforms including authored scale. |
| [`void view(const Program& s,V eye,V right,V up,V forward,Four projection)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L72) | Set the shader’s view origin, basis and projection. |
| [`bool sane(V p)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L78) | Reject nonfinite or excessively large imported vectors. |
| [`void loadAnimal(File& file, FaunaMesh& m)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L79) | Check animal indices and transforms, accumulate framing and foot data and upload pose buffers. |
| [`void makeSilk(U& array,int& count)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L145) | Generate an irregular web as connected ribbon triangles. |

**[`struct Point`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L146)**

One silk ribbon vertex with tangent and signed edge.

| Definition | Role |
|---|---|
| [`void FaunaMesh::draw(const Program& s,const FaunaDraw& d) const`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L176) | Choose the adjacent dual quaternion frames and issue the animal draw. |
| [`void Renderer::initFauna()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L191) | Load the shared wildlife bank, material programs and silk geometry. |
| [`void Renderer::drawFauna(const Camera& c,V right,V up,const Four& projection,V modes)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L209) | Draw visible animals, ground contact shadows and silk in the world pass. |
| [`void Renderer::specimen(int species,int clip,float phase,float yaw,int width,int height)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/fauna_render.cpp#L284) | Frame the selected clip and render its shadowed guide or defeat portrait. |

## horror_render.hpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.hpp)

**[`struct HorrorRender`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.hpp#L14)**

Independent close-up renderer with isolated depth storage and a compositing pass.

**[`struct HorrorRender::Mesh`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.hpp#L19)**

Geometry, joint table and tint for one apparition.

## horror_render.cpp

[Read the file](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp)

**[`struct Vertex`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp#L7)**

A packed 20-byte scare vertex with byte normals, part index and color.

| Definition | Role |
|---|---|
| [`void requireArt(bool ok)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp#L9) | Report a rejected creature bank and identify its authoring project. |
| [`bool valid(V p)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp#L12) | Bound imported positions and transform vectors. |
| [`void HorrorRender::init()`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp#L15) | Verify the bank header and each mesh, then upload 41 samples per rigid part. |
| [`void HorrorRender::draw(int id,float phase,int width,int height)`](https://github.com/LeEz1219/HouseRunner/blob/main/src/horror_render.cpp#L53) | Render the active phase to a separate stage and composite the ID-specific effect. |

---

[Wiki home](https://github.com/LeEz1219/HouseRunner/wiki/Home) · [Source page](https://github.com/LeEz1219/HouseRunner/blob/main/docs/reference/05-Graphics.md)
