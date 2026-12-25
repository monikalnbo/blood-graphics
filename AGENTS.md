# blood-graphics — agent guide

Software graphics for Blood: framebuffer rendering, 3D modelling with OBJ export, and a Qt-style UI layer rendered to images — one package, exported by module.

## Rules for AI agents using this package
- Namespace per module: `blood_graphics.<module>`. No imports; call qualified names.
- Zero dependencies. Minimum Blood version: 0.0.21 (tested 0.0.21 / 0.0.22, pre-alpha). Deterministic, no hidden state.
- Counter variables need types: `let i: i64 = 0` (else `untyped_literal`).
- String interpolation `"${expr}"`; no `+` concatenation, use `push`.
- Verify with `blood test` — inline tests are the specification.
- Install: `blood pkg add github:monikalnbo/blood-graphics@v0.1.0`.
- License APACHENC-1.0 source-available.

## Module index (find functions by module, then by name)
| `blood_graphics.render` | `render.blood` | 22 public items |
| `blood_graphics.model` | `model.blood` | 38 public items |
| `blood_graphics.ui` | `ui.blood` | 45 public items |

## Public API by module

### `blood_graphics.render`

- `pub struct Color`
- `pub fn Color.new(r: u8, g: u8, b: u8) -> Color { Color { r, g, b } }`
- `pub fn Color.black() -> Color { Color { r: 0, g: 0, b: 0 } }`
- `pub fn Color.white() -> Color { Color { r: 255, g: 255, b: 255 } }`
- `pub fn Color.red() -> Color { Color { r: 255, g: 0, b: 0 } }`
- `pub fn Color.green() -> Color { Color { r: 0, g: 200, b: 0 } }`
- `pub fn Color.blue() -> Color { Color { r: 0, g: 80, b: 255 } }`
- `pub struct Canvas`
- `pub fn Canvas.new(width: u64, height: u64, background: Color) -> Canvas`
- `pub fn Canvas.set_pixel(mut c: Canvas, x: i64, y: i64, color: Color)`
- `pub fn Canvas.get_pixel(c: Canvas, x: u64, y: u64) -> Color`
- `pub fn Canvas.clear(mut c: Canvas, color: Color)`
- `pub fn Canvas.fill_rect(mut c: Canvas, x: i64, y: i64, w: i64, h: i64, color: Color)`
- `pub fn Canvas.stroke_rect(mut c: Canvas, x: i64, y: i64, w: i64, h: i64, color: Color)`
- `pub fn Canvas.draw_line(mut c: Canvas, x0: i64, y0: i64, x1: i64, y1: i64, color: Color)`
- `pub fn Canvas.fill_circle(mut c: Canvas, cx: i64, cy: i64, radius: i64, color: Color)`
- `pub fn Canvas.stroke_circle(mut c: Canvas, cx: i64, cy: i64, radius: i64, color: Color)`
- `pub fn Canvas.to_ppm(c: Canvas) -> Vec<u8>`
- `pub fn Canvas.save_ppm(c: Canvas, path: str) needs { std.sys.Fs } fails { std.sys.IoError }`
- `pub fn Canvas.blend_pixel(mut c: Canvas, x: i64, y: i64, color: Color, alpha: u64)`
- `pub fn Canvas.fill_triangle(mut c: Canvas, x0: i64, y0: i64, x1: i64, y1: i64, x2: i64, y2: i64, color: Color)`
- `pub fn Canvas.vertical_gradient(mut c: Canvas, top: Color, bottom: Color)`

### `blood_graphics.model`

- `pub const PI: f64 = 3.141592653589793`
- `pub const TAU: f64 = 6.283185307179586`
- `pub fn sin(x: f64) -> f64`
- `pub fn cos(x: f64) -> f64`
- `pub struct Vertex`
- `pub fn Vertex.new(x: f64, y: f64, z: f64) -> Vertex { Vertex { x, y, z } }`
- `pub fn Vertex.add(a: Vertex, b: Vertex) -> Vertex`
- `pub fn Vertex.sub(a: Vertex, b: Vertex) -> Vertex`
- `pub fn Vertex.scale(a: Vertex, s: f64) -> Vertex`
- `pub fn Vertex.dot(a: Vertex, b: Vertex) -> f64 { a.x * b.x + a.y * b.y + a.z * b.z }`
- `pub fn Vertex.cross(a: Vertex, b: Vertex) -> Vertex`
- `pub struct Face`
- `pub fn Face.new(a: u64, b: u64, c: u64) -> Face { Face { a, b, c } }`
- `pub struct Mesh`
- `pub fn Mesh.new() -> Mesh`
- `pub fn Mesh.vertex_count(m: Mesh) -> u64 { m.vertices.len() }`
- `pub fn Mesh.face_count(m: Mesh) -> u64 { m.faces.len() }`
- `pub fn Mesh.is_empty(m: Mesh) -> bool { m.vertices.len() == 0 }`
- `pub fn Mesh.add_vertex(mut m: Mesh, v: Vertex) -> u64`
- `pub fn Mesh.add_face(mut m: Mesh, a: u64, b: u64, c: u64)`
- `pub fn Mesh.merge(mut m: Mesh, other: Mesh)`
- `pub fn Mesh.face_normal(m: Mesh, face_index: u64) -> Vertex`
- `pub fn Mesh.box(w: f64, h: f64, d: f64) -> Mesh`
- `pub fn Mesh.plane(w: f64, h: f64) -> Mesh`
- `pub fn Mesh.sphere(radius: f64, stacks: u64, slices: u64) -> Mesh`
- `pub fn make_box(w: f64, h: f64, d: f64) -> Mesh { Mesh.box(w, h, d) }`
- `pub fn make_plane(w: f64, h: f64) -> Mesh { Mesh.plane(w, h) }`
- `pub fn make_sphere(radius: f64, stacks: u64, slices: u64) -> Mesh`
- `pub fn Mesh.translate(mut m: Mesh, dx: f64, dy: f64, dz: f64)`
- `pub fn Mesh.scale(mut m: Mesh, sx: f64, sy: f64, sz: f64)`
- `pub fn Mesh.scale_uniform(mut m: Mesh, s: f64) { m.scale(s, s, s) }`
- `pub fn Mesh.rotate_x(mut m: Mesh, angle: f64)`
- `pub fn Mesh.rotate_y(mut m: Mesh, angle: f64)`
- `pub fn Mesh.rotate_z(mut m: Mesh, angle: f64)`
- `pub fn Mesh.to_obj(m: Mesh) -> str`
- `pub fn Mesh.save_obj(m: Mesh, path: str) needs { std.sys.Fs } fails { std.sys.IoError }`
- `pub fn to_obj(m: Mesh) -> str { m.to_obj() }`
- `pub fn save_obj(m: Mesh, path: str) needs { std.sys.Fs } fails { std.sys.IoError }`

### `blood_graphics.ui`

- `pub struct Color`
- `pub fn Color.new(r: u8, g: u8, b: u8) -> Color { Color { r, g, b } }`
- `pub fn Color.black() -> Color { Color { r: 0, g: 0, b: 0 } }`
- `pub fn Color.white() -> Color { Color { r: 255, g: 255, b: 255 } }`
- `pub fn Color.window_bg() -> Color { Color { r: 240, g: 240, b: 240 } }`
- `pub fn Color.title_bar() -> Color { Color { r: 53, g: 132, b: 228 } }`
- `pub fn Color.button_bg() -> Color { Color { r: 225, g: 225, b: 225 } }`
- `pub fn Color.button_pressed() -> Color { Color { r: 180, g: 205, b: 245 } }`
- `pub fn Color.border() -> Color { Color { r: 120, g: 120, b: 120 } }`
- `pub fn Color.text() -> Color { Color { r: 30, g: 30, b: 30 } }`
- `pub struct Framebuffer`
- `pub fn Framebuffer.new(width: u64, height: u64, background: Color) -> Framebuffer`
- `pub fn Framebuffer.set_pixel(mut f: Framebuffer, x: i64, y: i64, color: Color)`
- `pub fn Framebuffer.get_pixel(f: Framebuffer, x: u64, y: u64) -> Color`
- `pub fn Framebuffer.fill_rect(mut f: Framebuffer, x: i64, y: i64, w: i64, h: i64, color: Color)`
- `pub fn Framebuffer.stroke_rect(mut f: Framebuffer, x: i64, y: i64, w: i64, h: i64, color: Color)`
- `pub fn Framebuffer.to_ppm(f: Framebuffer) -> Vec<u8>`
- `pub fn Framebuffer.save_ppm(f: Framebuffer, path: str) needs { std.sys.Fs } fails { std.sys.IoError }`
- `pub fn text_width(text: str, scale: i64) -> i64`
- `pub fn Framebuffer.draw_text(mut f: Framebuffer, x: i64, y: i64, text: str, color: Color, scale: i64)`
- `pub enum WidgetKind`
- `pub struct Widget`
- `pub fn Widget.panel(id: u64) -> Widget`
- `pub fn Widget.label(id: u64, text: str) -> Widget`
- `pub fn Widget.button(id: u64, text: str) -> Widget`
- `pub fn Widget.set_geometry(mut w: Widget, x: i64, y: i64, width: i64, height: i64)`
- `pub fn Widget.hit_test(w: Widget, px: i64, py: i64) -> bool`
- `pub fn Widget.is_button(w: Widget) -> bool { w.kind is .Button }`
- `pub fn Widget.paint(w: Widget, mut f: Framebuffer)`
- `pub struct BoxLayout`
- `pub fn BoxLayout.vbox(spacing: i64, margin: i64) -> BoxLayout`
- `pub fn BoxLayout.hbox(spacing: i64, margin: i64) -> BoxLayout`
- `pub fn BoxLayout.arrange(l: BoxLayout, x: i64, y: i64, w: i64, h: i64, mut widgets: Vec<Widget>)`
- `pub enum EventKind`
- `pub struct UiEvent`
- `pub const TITLE_BAR_H: i64 = 28`
- `pub struct Window`
- `pub fn Window.new(title: str, width: u64, height: u64) -> Window`
- `pub fn Window.add(mut win: Window, move widget: Widget)`
- `pub fn Window.set_layout(mut win: Window, layout: BoxLayout)`
- `pub fn Window.render(win: Window) -> Framebuffer`
- `pub fn Window.mouse_down(mut win: Window, px: i64, py: i64)`
- `pub fn Window.mouse_up(mut win: Window, px: i64, py: i64)`
- `pub fn Window.poll_event(mut win: Window) -> Option<UiEvent>`
- `pub fn Window.save_ppm(win: Window, path: str) needs { std.sys.Fs } fails { std.sys.IoError }`

