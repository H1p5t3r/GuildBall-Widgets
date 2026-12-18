# Guild Ball Widgets

[Open the widget menu](https://h1p5t3r.github.io/GuildBall-Widgets/)

## ΔL goal runs

[Open the goal run widget](https://h1p5t3r.github.io/GuildBall-Widgets/delta-l.html)

Drag the runner and blockers, choose their base sizes, and compare the shortest route into kicking range with the clear approach. The diagram labels the movement segments, bends, kick distance and extra distance **ΔL = L − L₀**.

- **Avoid melee zones** switches between physical body blocking and staying outside the blockers' melee zones. Each blocker can have **None, 1″, 2″ or 3″** reach.
- Avoidance keeps **0.1″ beyond melee range**. A runner starting inside a zone or that clearance buffer is flagged instead of being moved automatically.
- Kick ranges and movement allowances are **2″, 3″, 4″, 6″ and 8″**. Editable model positions snap to **0.1″**; arrow buttons also move models by **0.1″**.
- Base sizes remain exact. Ranges account for base edges, and the full route accounts for the runner's base. Optional clearance geometry shows the space the runner's centre must avoid.
- The path is the continuous geometric minimum. Its tangent points and final shooting position are not constrained to a 0.1″ placement grid.

This is a geometry demonstration: melee avoidance is an optional path constraint, with no attack, counter, parting-blow or post-goal movement simulation.

### Embed the goal run widget

For sites that support HTML embeds:

```html
<iframe
  src="https://h1p5t3r.github.io/GuildBall-Widgets/delta-l.html"
  title="Guild Ball ΔL goal run widget"
  width="100%" height="1100" style="border:0"
  loading="lazy" sandbox="allow-scripts">
</iframe>
```

Adjust the iframe height to suit your article layout; narrow screens can require more vertical space.

## Movement gaps

[Open the movement gap calculator](https://h1p5t3r.github.io/GuildBall-Widgets/gap.html)

Select the moving base, both blocking bases, and an approach angle. The diagram starts at the minimum edge-to-edge gap. Move the slider to test a fixed gap, then choose **Test move** to see where the model travels or stops.

- **0°** means crossing perpendicular to the line through the blocking bases’ centers.
- **Blue dots** mark contact at the minimum gap. **Red hatching** shows overlap along a blocked route.
- Each grid square represents one inch. The diagram uses exact values and the heading rounds the minimum up to the next 0.01 inch and 0.1 mm.

The calculator finds the best straight path at the chosen angle, allowing contact without overlap. A model with a fixed starting position may need more room. It only checks base clearance.

### Embed the gap calculator

```html
<iframe
  src="https://h1p5t3r.github.io/GuildBall-Widgets/gap.html"
  title="Guild Ball movement gap calculator"
  width="100%" height="760" style="border:0"
  loading="lazy" sandbox="allow-scripts">
</iframe>
```

## Run locally

Open either widget HTML file in a browser. Each calculator includes its own geometry code; the exported goal run page also includes its presentation runtime.

This is an unofficial fan-made tool.
