Building a terminal UI library in **Mojo** works best when each step teaches one systems or UI concept and leaves you with a runnable artifact you can inspect in **Kitty** or **Ghostty**.

1. **Set Up a Minimal Mojo CLI and C Shim Boundary:** Prerequisite: Mojo toolchain installed; isolate OS calls early.
Create a small library/project layout that separates **pure Mojo logic** (layout, buffers, encoders) from **OS/TTY calls** (`termios`, `ioctl`, `read`/`write`, `SIGWINCH`).

* **What you learn:** How Mojo modules and structs organize code, and how to call C standard/POSIX functions cleanly without scattering OS specifics across widgets.
* **Done when:** A Mojo binary prints terminal rows/columns and restores terminal settings cleanly on exit.


2. **Implement Raw Mode, Teardown Guards, and Event Parsing:**
Switch `stdin` into raw mode so keys and mouse sequences arrive immediately instead of waiting for Enter, and guarantee terminal state restoration on normal exit, errors, or signals.

* **What you learn:** TTY line discipline, ANSI/CSI escape sequences, SGR mouse reporting (`1006`), and safe teardown so your shell is never left broken.
* **Done when:** Pressing keys, resizing the window (`SIGWINCH`), or clicking/scrolling with the mouse logs structured events (`KeyEvent`, `MouseEvent`, `ResizeEvent`).


3. **Build a 2D Cell Grid and Differential Text Renderer:**
Represent the screen as a flat array of `Cell` structs (character/glyph, foreground RGB, background RGB, style flags) and compare a **next buffer** against a **current buffer** to emit only changed cells.

* **What you learn:** Memory layout, cache-friendly flat arrays vs. nested arrays, 24-bit truecolor escape codes, and cursor/state minimization.
* **Done when:** You can draw boxes, labels, and moving text at high frame rates without full-screen flicker.


4. **Create a Retained Element Tree and Box/Flex Layout Pass:**
Define UI nodes (such as `Box`, `Text`, `Canvas`) with layout constraints (direction, padding, gap, flex grow/shrink, min/max size) and compute concrete `(x, y, width, height)` rectangles on resize or tree changes.

* **What you learn:** Retained-mode UI trees, recursive layout passes, ownership/borrowing (`borrowed`, `mut`, `owned`) in Mojo, and separation of layout from drawing.
* **Done when:** Nested containers resize proportionally and clip or align text predictably as the terminal window changes size.


5. **Add Kitty Graphics Protocol RGBA Surfaces and Z-Layering:**
Add an RGBA pixel buffer type (`width * height * 4` bytes) and emit **Kitty graphics protocol** escape sequences (`f=32` for raw RGBA) with base64 chunking, image IDs (`i`), dimensions (`s`, `v`), and `z`-index placement.

* **What you learn:** Premultiplied/straight alpha compositing, `SIMD` vector operations in Mojo for pixel math, cell-to-pixel sizing (`CSI 16t` / `CSI 14t`), and layering RGBA behind (`z < 0`) or above (`z > 0`) text cells.
* **Done when:** Kitty or Ghostty renders an alpha-blended card, gradient, or sparkline alongside selectable text cells without re-uploading static images every frame.


6. **Wire Hit-Testing, Focus, Scroll, and Capability Fallbacks:**
Walk the laid-out node tree in reverse paint order (`z` and child order) to map mouse coordinates to interactive nodes, track keyboard focus/scroll offsets, and fall back to text/Unicode blocks when graphics support is absent.

* **What you learn:** Event bubbling/hit-testing, state management across frames, and graceful degradation across terminal environments.
* **Done when:** A small demo app—such as a dashboard with a scrollable log list, selectable tabs, and an RGBA chart or translucent overlay—works interactively.


---

### Recommended Learning Order Within the Codebase

Keep the first three steps strictly **text-only** so bugs in raw mode or layout do not mix with graphics protocol parsing. Once cell diffing and layout rectangles work reliably, add the RGBA layer in Step 5 and connect pointer/scroll interaction in Step 6.
