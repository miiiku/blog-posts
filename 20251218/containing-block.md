# CSS 中 `position: fixed` 子元素为何受父级 `transform` 影响？

示例代码：

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    .parent {
      position: fixed;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      width: 300px; height: 100px;
      background: rgba(255,0,0,0.7);
      z-index: 10;
      pointer-events: none;  /* 关键：让父容器不挡点击 */
    }

    .fixed-btn {
      position: fixed;
      width: 80%;
      height: 60px;
      background: rgba(0,0,255,0.8);
      z-index: 15;
      border: 2px solid yellow;  /* 加个边框看清边界 */
      border-radius: 10px;
      inset: 0;
      margin: auto;
    }
  </style>
</head>
<body>
  <div class="parent">
    <button class="fixed-btn">我是屏幕宽度80%的按钮</button>
    <button>我是普通按钮</button>
  </div>
</body>
</html>
```

在代码示例中，`.fixed-btn` 按钮使用了 `position: fixed`，但它的宽度（`width: 80%`）和位置（通过 `inset: 0; margin: auto;` 实现居中）似乎受到了父级 `.parent` 的影响，而不是相对于视口（viewport）全屏。这正是因为父级应用了 `transform: translate(-50%, -50%)`。

### 核心原理：Containing Block（包含块）的变化

- 正常情况下，`position: fixed` 元素的**包含块**是**初始包含块**（initial containing block），即视口（浏览器窗口）。这意味着：
  - 它相对于整个屏幕定位。
  - `width: 100%` 会是视口的 100%。
  - `inset: 0` 会覆盖整个视口。

- 但是，根据 CSS Transforms Module Level 1 规范（以及 MDN 文档）：
  > 如果一个元素的祖先元素（包括父级）设置了 `transform` 属性值为 **non-none**（即任何有效的变换，如 `translate()`、`scale()`、`rotate()` 等），则这个祖先元素会为所有后代元素（包括 `position: fixed` 和 `position: absolute` 的元素）**建立一个新的包含块**。

  这会导致 `position: fixed` 子元素不再相对于视口定位，而是相对于这个应用了 `transform` 的祖先元素定位，就像变成了 `position: absolute` 一样。

在代码中：
- `.parent` 有 `transform: translate(-50%, -50%)`，它创建了一个新的包含块。
- `.fixed-btn` 的包含块变成了 `.parent`（宽 300px，高 100px）。
- 因此：
  - `width: 80%` 是父级的 80%（约 240px），而不是视口的 80%。
  - `inset: 0; margin: auto;` 也会相对于父级居中，导致按钮只在父容器内“全屏”居中，而不是整个屏幕。

即使 `transform` 是 `translate(0,0)` 或其他“无视觉变化”的值，也会触发这个行为，因为规范只关心是否为 `none`。

### 其他会导致相同情况的属性

不止 `transform`，以下属性在祖先元素上设置时，也会为 `fixed` 和 `absolute` 后代建立新包含块（根据 CSS 规范和浏览器实现）：

- **`perspective`**：非 `none` 值（用于 3D 变换）。
- **`filter`**：非 `none` 值（如 `blur(5px)`、`grayscale(100%)` 等）。注意：浏览器对 `filter` 的支持可能有细微不一致。
- **`will-change`**：值为 `transform`、`perspective` 或 `filter` 时（暗示即将变换，浏览器提前优化）。
- **`contain`**：值为 `paint`、`strict` 或 `content` 时（用于性能优化）。
- **`backdrop-filter`**：某些情况下类似 `filter`。

这些属性都会“激活”一个新的层（stacking context 或 containing block），让 `position: fixed` 子元素“固定”在该祖先内，而不是视口。

### 为什么规范这样设计？

- 主要是为了**渲染性能和一致性**：当元素被变换时，浏览器需要创建一个独立的坐标系来处理子元素。如果 `fixed` 子元素仍相对于视口，复杂变换下会增加渲染难度（例如，子元素需“穿透”变换层）。
- 这在 GPU 加速层（compositing layers）中更高效。

### 如何避免或修复？

- **移除祖先的 `transform`**：用 `top: 50%; left: 50%; margin-left: -150px; margin-top: -50px;` 等替代居中（但可能影响动画性能）。
- **将 fixed 元素移出有 transform 的祖先**：放在更高层级的容器中。
- **如果需要固定在视口**：确保从根元素到该元素的路径上没有上述属性。

这个行为是 CSS 规范的故意设计（自 2011 年左右引入），并非 bug，常让开发者感到意外，但理解后就能避免坑。