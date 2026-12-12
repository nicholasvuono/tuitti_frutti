# tuitti_frutti

### Overview
`tuitti_frutti` is a retained-mode, hybrid terminal UI framework written in Mojo. Instead of forcing every visual element into box-drawing characters or Braille approximations, it treats modern terminals as a layered 2D compositor—combining a differential character-cell grid with true 32-bit RGBA pixel surfaces via the Kitty graphics protocol.

### Why Hybrid Rendering?
Traditional TUI libraries excel at fast text grids, while pure graphics-mode renderers lose native terminal features like crisp subpixel font rendering, text selection, and accessibility. By compositing both layers together, you get the strengths of each:

   - Default Text Layer: Crisp typography, copy-pasteable text, code blocks, tables, and focusable inputs rendered through an ANSI/truecolor diffed cell buffer.

   - RGBA Graphics Layer: Smooth gradients, alpha-blended cards and modals, charts, icons, and custom surfaces rendered via Kitty graphics protocol placements (f=32) and SIMD-accelerated pixel buffers.

   - Z-Index Layering: Place translucent RGBA panels behind text (z < 0) for web-like card depth, or render badges and floating overlays above text (z > 0).

### Core Architecture

   - Retained UI Tree & Flexbox-Style Layout: Build interfaces from nested containers and widgets with constraints for direction, padding, gap, alignment, and z-order.

   - Differential Cell & Image Updates: Only modified text cells emit escape sequences, and static RGBA surfaces are uploaded once and repositioned by ID rather than re-transmitted every frame.

   - Input & Hit-Testing: Parses raw keyboard, resize (SIGWINCH), and SGR mouse events, walking the laid-out tree in reverse paint order for pointer hover, click, and scroll dispatch.

   - Graceful Fallback: Automatically detects terminal graphics capabilities and falls back to 24-bit color blocks and Unicode glyphs in terminals without Kitty graphics protocol support.
