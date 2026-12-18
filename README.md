# Guild Ball Widgets

[Open the movement gap calculator](https://h1p5t3r.github.io/GuildBall-Widgets/gap.html)

Select the moving base, both blocking bases, and an approach angle. The diagram starts at the minimum edge-to-edge gap. Move the slider to test a fixed gap, then choose **Test move** to see where the model travels or stops.

- **0°** means crossing perpendicular to the line through the blocking bases’ centers.
- **Blue dots** mark contact at the minimum gap. **Red hatching** shows overlap along a blocked route.
- Each grid square represents one inch. The diagram uses exact values and the heading rounds the minimum up to the next 0.01 inch and 0.1 mm.

The calculator finds the best straight path at the chosen angle, allowing contact without overlap. A model with a fixed starting position may need more room. It only checks base clearance.

## Embed in an article

For sites that support HTML embeds, use the direct widget address.

```html
<iframe
  src="https://h1p5t3r.github.io/GuildBall-Widgets/gap.html"
  title="Guild Ball movement gap calculator"
  width="100%" height="760" style="border:0"
  loading="lazy" sandbox="allow-scripts">
</iframe>
```

## Run locally

Open `gap.html` in a browser. The calculator is self-contained and works offline.

This is an unofficial fan-made tool.
