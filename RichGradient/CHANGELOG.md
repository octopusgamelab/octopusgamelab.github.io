# Changelog

## 1.1.0

Changed:

- `Fixed` mode now matches Unity's `Gradient`: each key fills the range before it instead of the range after it. Gradients that use `Fixed` mode will look different after updating.
- If more than 32 keys are passed from code, the first 32 by time are kept instead of the first 32 in the given order.
- The Location field shows at most one decimal. The exact position is kept.

Added:

- Support for Unity 6.3 and 6.7.
- Double-click a color key to open the color picker.
- Eyedropper in the gradient editor.
- The Inspector shows a dash when the selected objects have different gradients.

Fixed:

- Keys at the same location could swap order or be removed when clicking in the editor. Hard color stops are now kept.
- Edit > Delete could remove two keys, and Backspace in the Location field removed the selected key.
- The Location field could not be focused.
- Clicking a full key row could move the selected key.
- Editing several objects at once could lose keys.
- Errors in the gradient editor after the selection changed or the Inspector was rebuilt.
- The Inspector could show the preview of a different gradient.
- Slow Inspector drawing with more than 8 gradients visible.
- Static field warnings in Unity 6.5 or newer when Domain Reload is disabled.

## 1.0.0

Initial release.

- `RichGradient`: a serializable gradient with up to 32 color keys and 32 alpha keys.
- `Blend`, `Fixed`, and `PerceptualBlend` (OKLab) gradient modes.
- Custom Inspector swatch and gradient editor window.
- `FromGradient` / `ToGradient` conversion with Unity's built-in `Gradient`.
- No render-pipeline dependency. Tested in Unity 2022.3, 2023.2, and 6000.0, in the Built-in and Universal Render Pipelines, in Linear and Gamma color space.
