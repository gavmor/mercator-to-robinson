# ImGui addon evaluation (drawing/layers/color)

Drawing uses Dear ImGui's own ImDrawList primitives via kit bindings (`add_line_screen`, `add_circle_filled_screen`, `invisible_button`, `mouse_x/y/down`), and color uses built-in `ColorEdit3` via kit `ui.color_edit` (0.5.5) plus palette swatches. Layers are app state (base/graticule/Tissot/drawing toggles), not a widget.

DearWidgets (soufianekhiat/DearWidgets, CC0) was evaluated: DrawLists/Interactions helpers, HueSelector, Slider2D/SliderN, color-grading and image widgets. Leverage/learn: its Interactions hover/drag-region pattern is the model our canvas hitbox follows, HueSelector is a possible future brush control, and Slider2D would fit a centre lon/lat pad if translation/rotation affordances land. Not vendored: it brings ImPlatform + Sharpmake build machinery and a broad graphics surface to replace a handful of ImDrawList calls and the built-in color picker; revisit if Slider2D or its scopes/analysis widgets become product requirements, vendoring pinned CC0 sources then.

Also rejected for this surface (kit KIT.md): ImGuizmo (3D gizmos), imgui-node-editor (node graphs), ImGuiColorTextEdit (code editing). ImGuiFileDialog (MIT) is already vendored as kit `:ui/file-dialog`.
