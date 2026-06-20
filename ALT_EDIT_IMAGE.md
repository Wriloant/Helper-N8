# OPTIONAL — native PNG output via the Edit Image node

The shipped workflow composites with a **Code → SVG** node because it needs no system
dependencies and works in any n8n install. If you specifically want a **raster PNG**
produced by n8n's built-in node, here's the swap. It only works reliably when n8n runs in
**Docker** (the Docker image bundles ImageMagick + fonts that the Edit Image node needs).

## Run n8n in Docker
```bash
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

## Replace "Compose Post Image (SVG)" with two nodes

**A. Brand Logo (Code)** — load the embedded logo as binary:
```js
const b64 = "PASTE_THE_CONTENTS_OF_assets/logo.b64_HERE";
const buf = Buffer.from(b64, "base64");
const logo = await this.helpers.prepareBinaryData(buf, "logo.png", "image/png");
return [{ json: $input.first().json, binary: { logo } }];
```

**B. Compose Post Image (Edit Image)** — Operation **Multi Step**, with these operations
in order (Property Name = `data`):
1. **Create** — Background Color `#0E7C4B`, Width `1080`, Height `1080`.
2. **Text** — Text `={{ $('Check Word Count').item.json.headline }}`, Font Size `64`,
   Font Color `#FFFFFF`, Position X `90`, Position Y `820`.
3. **Composite** — Composite Image Property `logo`, Operator `Over`,
   Position X `880`, Position Y `40`  (top-right).
Output: File Format `png`.

Wire it as: `Needs Retry? (false)` → **Brand Logo** → **Compose Post Image** → **Human Approval**.

## Trade-offs (worth saying out loud in an interview)
- **Pro:** true PNG from a native node; no hand-written SVG.
- **Con:** depends on ImageMagick/fonts (Docker), absolute pixel positioning is fiddlier
  than SVG layout, and the Text operation has a long-standing "empty buffer" edge case on
  some inputs. That dependency/fragility is exactly why the default build uses SVG.
