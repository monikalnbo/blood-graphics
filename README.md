# blood-graphics

English | [简体中文](README.zh-CN.md)

Software graphics for Blood: framebuffer rendering, 3D modelling with OBJ export, and a Qt-style UI layer rendered to images — one package, exported by module.

Headless-first: everything renders to memory/files, so agents can verify output in tests.

Blood is a language AI agents write code in, and most Blood code is
AI-generated with little human review. This package is designed for
that: predictable names, simple signatures, structured machine-readable
errors, copyable examples, deterministic behaviour, no hidden global
state, and inline tests as the specification (`blood test` verifies
every module). One big package on purpose — an agent does not care how
large a package is, only whether the function it needs works.

**Minimum Blood version: 0.0.21.** Tested on Blood 0.0.21, 0.0.22, 0.0.23, 0.0.24, 0.0.25, 0.0.26, 0.0.27, 0.0.28 and 0.0.29 (CI matrix: latest + previous) (pre-alpha). Zero dependencies beyond `std`.

## Blood version compatibility

Like Minecraft mods, each Blood version gets its own adapted release.
Pick the package build that matches your Blood toolchain:

| Blood version | Package release | Status |
|---|---|---|
| 0.0.21 | [v0.1.0-blood0.0.21](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.21) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.22 | [v0.1.0-blood0.0.22](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.22) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.23 | [v0.1.0-blood0.0.23](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.23) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.24 | [v0.1.0-blood0.0.24](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.24) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.25 | [v0.1.0-blood0.0.25](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.25) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.26 | [v0.1.0-blood0.0.26](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.26) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.27 | [v0.1.0-blood0.0.27](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.27) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.28 | [v0.1.0-blood0.0.28](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.28) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |
| 0.0.29 | [v0.1.0-blood0.0.29](https://github.com/monikalnbo/blood-graphics/releases/tag/v0.1.0-blood0.0.29) | ✅ tested ([CI](https://github.com/monikalnbo/blood-graphics/actions)) |

## Quick verification & boundary contract

| Item | Value |
|---|---|
| **Entry point** | [`render.blood`](https://github.com/monikalnbo/blood-graphics/blob/main/render.blood) (plus [`model.blood`](https://github.com/monikalnbo/blood-graphics/blob/main/model.blood), [`ui.blood`](https://github.com/monikalnbo/blood-graphics/blob/main/ui.blood)) |
| **Verified compiler** | Blood `0.0.21`, `0.0.22`, `0.0.23`, `0.0.24`, `0.0.25`, `0.0.26`, `0.0.27`, `0.0.28`, `0.0.29` (+ `latest` canary in CI) |
| **One-command check** | `blood check && blood test` |
| **Negative fixtures** | Out-of-bounds pixel clipping (`set_pixel` / `get_pixel`) and degenerate rect guards (`stroke_rect`) verified in inline tests |

**Blood vs. Host boundary:** Blood owns software rasterization, geometry, and widget layout into an in-memory RGB framebuffer (`to_ppm` / OBJ). The host must provide OS windowing, native event loop, filesystem persistence (`std.sys.Fs`), and real Unicode font shaping (built-in font is a 5×7 ASCII bitmap placeholder).


## Install

```sh
blood pkg add github:monikalnbo/blood-graphics@v0.1.0
# or vendor locally with blood-pip:
blood-pip install blood_graphics --target my-app
```

## Modules

| Module | File | API size |
|---|---|---|
| `blood_graphics.render` | `render.blood` | 22 public items |
| `blood_graphics.model` | `model.blood` | 38 public items |
| `blood_graphics.ui` | `ui.blood` | 45 public items |

Call functions by qualified name, e.g. `blood_graphics.<module>.function(...)`.
There are no imports in Blood.

## Example

```blood
let canvas = blood_graphics.render.Canvas.new(320, 240, blood_graphics.render.Color.black())
canvas.fill_circle(160, 110, 46, blood_graphics.render.Color.new(240, 180, 60))
canvas.save_ppm("demo.ppm")?
```

More copyable examples live in each module's inline tests.

## Tests

```sh
blood test   # runs every module's inline tests
```

CI (`.github/workflows/ci.yml`) runs the same on push and pull requests.

## Contributing

Pull requests are reviewed before merge. A PR must: pass `blood test`
(CI shows the status), explain what changed and why, and add or update
inline tests for new behaviour. AI assistance is welcome — disclose it
in the PR description.

### Early launch incentive

As an early launch incentive for early contributors: **three merged
PRs = $0.50**. Submit three PRs across the five Blood ecosystem
packages (blood-kit, blood-graphics, blood-net, blood-agent,
blood-pip); only PRs that pass CI and are merged count, trivial or
spam PRs do not. Rewards are paid out together by the maintainer,
lnbo, on the project's first anniversary. To claim yours, email
3874471438@qq.com and confirm the payout channel privately — please
do not post payment details in PRs or issues.

## Limitations & compatibility

- Blood is pre-alpha (tested 0.0.21 / 0.0.22 / 0.0.23 / 0.0.24 / 0.0.25 / 0.0.26 / 0.0.27 / 0.0.28 / 0.0.29): no back-compat before 1.0, APIs may need
  adjustment per Blood release. Only core language + `std` services are
  used, to stay portable.
- Blood ships official packages (`pkg/math`, `pkg/http`, `pkg/ui`, …)
  and a rich `std`. This is a lightweight, readable, agent-friendly
  alternative set, not a replacement for the official packages.
- Module-specific limits are documented at the top of each `.blood` file.

## License

APACHENC-1.0 (Apache License 2.0 + NO CLAUDE exclusion) — **source-available**,
not OSI open source. See [LICENSE](LICENSE).
