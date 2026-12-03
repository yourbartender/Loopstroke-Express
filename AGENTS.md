### Workspace Overview & Product Scope
- **Project**: **Loopstroke Express** (`v1.0.0`, `com.loopstroke.express`) — distraction-free, stylus-first live-drawn looping animation sketchbook for iPad/Android tablets, macOS desktop (`WKWebView`), and modern browsers (Web/PWA).
- **Git Repo**: `origin` -> `https://github.com/yourbartender/Loopstroke-Express.git` (`main` branch).
- **Express vs. Pro Scope Boundary**:
  - **Keep in Express**: WebGL2 60–120 FPS instanced loop engine, coalesced stylus/pen events (`pressure`, `tiltX`, `tiltY`), macOS native tablet bridge (`__LOOPSTROKE_TABLET__`), two-finger tap Undo / three-finger tap Redo, two-finger trackpad brush resize + live shape/size preview, 10 curated brushes + up to 8 custom PNG brush imports, asymmetric **Flip**, 4 layers (`Normal`, `Add`, `Difference`, `Multiply`), `LOOP / PING-PONG / HOLD` + `1s/2s/4s/8s` cycles + BPM/Tap tempo + `TRAIL` decay, non-blocking `FloatBox` UI, PNG & 60 FPS video export + Share Sheet.
  - **Keep OUT of Express (Pro-only)**: No DMX/Art-Net/sACN, OSC, MIDI Learn, Syphon, NDI, WebSocket `/output` relay, projection mapping/warping, 8-channel LFO matrix, audio FFT/Beat Drive, text brush, or diagnostics.

### Tech Stack & Prerequisites
- **Frontend**: React 19, TypeScript 5.7 (`strict: true`, `@/*` -> `src/*`), Vite 6, Tailwind CSS v4, Lucide icons, WebGL2.
- **Native macOS Host (`Loopstroke Express.app`)**: Lightweight Swift + AppKit + `WKWebView` (`macos/LoopstrokeExpressApp.swift`), compiled directly via `swiftc` with Apple system frameworks only (`Cocoa`, `WebKit`, `Network`, `UniformTypeIdentifiers`, `AVFoundation`). No third-party native frameworks or bridging headers.
- **Prerequisites (New Mac Setup)**:
  - macOS on Apple Silicon (`arm64`) for building `Loopstroke Express.app`
  - Xcode Command Line Tools (`xcode-select --install` for `swiftc`, `iconutil`, `codesign`)
  - Node.js >= 20 (`npm`)

### Commands
- `npm install` — install JS/TS dependencies.
- `npm run dev` — start Vite dev server (`:5173`, `--host` LAN enabled).
- `npx tsc --noEmit` — TypeScript check (must exit `0` before committing/building).
- `npm run build` — type-check + build static Web/PC/PWA bundle into `dist/`.
- `npm run preview` — preview production `dist/` bundle locally.
- `npm run build:app` — run `tsc && vite build` then execute `tools/build-macos-app.mjs` to generate `Loopstroke Express.app` and `Loopstroke-Express-macOS-AppleSilicon.zip`.

### Key Files
- `src/engine/engine.ts` — `ExpressEngine` (`LoopMode`, `BakedStamp`, `RecordedStroke`, 4 `LayerState`s, transport clock, undo/redo history up to 30 snapshots, smooth curve heading interpolation, `MAX_STROKES_PER_LAYER = 80`, `MAX_BRUSH_SIZE = 400`, random color helpers).
- `src/engine/renderer.ts` — `ExpressGLRenderer` (`ExpressBlendMode`: `normal`, `add`, `difference`, `multiply`), instanced stamp shaders (`STAMP_VERT`, `STAMP_FRAG`), ping-pong FBO compositing (`COMP_FRAG`, `compFBO` / `compAltFBO`), tip texture cache (`invalidateTipTexture`).
- `src/engine/brushes.ts` — `EXPRESS_BRUSHES` (10 presets: `hard`, `soft`, `water`, `calli`, `chalk`, `spray`, `leaf`, `rake`, `splat`, `glow`), procedural 512×512 tip masks (`tipMask`), custom PNG brush importer/normalizer (`importPngBrush`, `MAX_CUSTOM_BRUSHES = 8`, persisted in `localStorage` under `loopstroke_express_custom_brushes`).
- `src/engine/export.ts` — `exportPng`, `shareCanvas` (`navigator.share`), `VideoRecorder` (`MediaRecorder` selecting WebM or Safari/WKWebView MP4).
- `src/components/FloatBox.tsx` — Draggable, minimizable floating window wrapper with `localStorage` position persistence (`loopstroke_express_<id>_pos`), viewport clamping on mount & resize, and `pointerdown` filtering on interactive header controls.
- `src/components/CanvasView.tsx` — WebGL2 `<canvas>`, live brush size & tip-shape preview overlay `<canvas>`, two-finger trackpad `wheel` brush resizer, debounced 2-finger tap Undo / 3-finger tap Redo, and stroke limit banner.
- `src/components/TopBar.tsx`, `BrushDock.tsx`, `ColorPalette.tsx`, `LayerDock.tsx`, `ExportModal.tsx` — Studio UI controls and non-blocking `FloatBox` export window.
- `src/App.tsx` — Root app wiring keyboard shortcuts (`Space`, `Cmd/Ctrl+Z`, `Cmd/Ctrl+Shift+Z`, `Cmd/Ctrl+Y`, `1`–`4`, `[` / `]`) and native macOS menu custom events (`loopstroke:undo`, `loopstroke:redo`, `loopstroke:clear`, `loopstroke:export-png`, `loopstroke:open-export`).
- `macos/LoopstrokeExpressApp.swift` & `tools/build-macos-app.mjs` — `LocalAssetServer` (`127.0.0.1:17430+`), `NSEvent` tablet pressure/tilt bridge (`window.__LOOPSTROKE_TABLET__`), `loopstrokeSave` blob/dataURL `NSSavePanel` + `AVAssetExportSession` remuxing, `WKUIDelegate` (`NSOpenPanel` + `NSAlert` alert/confirm sheets), icon generator, and ad-hoc `codesign`.

### Architectural & Technical Invariants
- **Tip-Space Flip**: In `STAMP_VERT` (`src/engine/renderer.ts`), `a_rotFlip.yz` scales `local` *before* rotation by `a_rotFlip.x` so `FLIP` mirrors across the brush's local stroke direction rather than screen axes.
- **Exact Premultiplied Difference Blend**: `ExpressGLRenderer.renderComposition` uses ping-pong FBOs (`compFBO` / `compAltFBO`) and `COMP_FRAG` so `normal`, `add`, `difference`, and `multiply` match premultiplied alpha math across all WebGL2 GPUs and Safari.
- **Ping-Pong & Trail Timing**: `renderLayersFrame()` handles `pingpong` directional trail aging (`goingForward ? relHead - st : st - relHead`) and avoids modulo wrap-back pops when `playhead < loopStart`; `ExportModal` converts `engine.loopLength` from milliseconds to seconds (`loopLength / 1000`).
- **Stylus & Coalesced Fallbacks**: `handlePointerMove` falls back to `[native]` when `getCoalescedEvents()` returns `[]`, clamps `lastStampDist` carry-over (`Math.max(0.001, step - lastStampDist)`), and reads `window.__LOOPSTROKE_TABLET__` when active in macOS `WKWebView`.
- **No Silent `confirm()` / `alert()` Failures**: Clear actions in `TopBar` and `LayerDock` push undo history and clear immediately without blocking dialogs, and `LoopstrokeExpressApp.swift` implements `runJavaScriptAlertPanelWithMessage` and `runJavaScriptConfirmPanelWithMessage` via `NSAlert`.
- **No Hardcoded User Paths**: All paths are relative (`rootDir` in `tools/build-macos-app.mjs`, `@/*` in `tsconfig.json`/`vite.config.ts`). Renaming or moving the repo folder works cleanly (just keep `Loopstroke Express.app` aligned with `.gitignore` and `tools/build-macos-app.mjs` if renaming the bundle).

### Local App Data & Gitignored Artifacts
- **Gitignored build outputs**: `node_modules/`, `dist/`, `Loopstroke Express.app/`, `Loopstroke-Express-macOS-AppleSilicon.zip`, `.tmp_*`, `.DS_Store`.
- **macOS `WKWebView` runtime data** (outside the repo, if using the desktop `.app`):
  - `~/Library/WebKit/com.loopstroke.express/` — `localStorage` (`loopstroke_express_*_pos`, `loopstroke_express_custom_brushes`)
  - `~/Library/Preferences/com.loopstroke.express.plist` — saved window frame (`LoopstrokeExpressMainWindow`)

### Current Roadmap / Next Steps
- Live-test current build in browser (`npm run dev`) and macOS (`Loopstroke Express.app`) for Ping-Pong/Trail feel, custom PNG brush rendering, and mobile Safari/Chrome video export.
- Implement touchscreen pinch-to-zoom and two-finger canvas pan in `CanvasView.tsx`.
- Optional Capacitor wrapping (`com.loopstroke.express`) for App Store / Google Play distribution.
