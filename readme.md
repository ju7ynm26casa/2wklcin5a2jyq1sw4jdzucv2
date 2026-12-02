# One-pass full-frame detection vs the current tiled scan

Review note for `resnetv2_gl` (ResNet-v2 18/34/50, OpenGL 4.3 compute, trained at `S = 128`). It compares what the live path does now with **one-pass detection on the full frame** (a fully convolutional / per-cell head), what would have to change to build that, and the tradeoffs.

Numbers below are for the default **S = 128** on a **1920×1080** window unless stated. Feature-map sizes come from the layer maths in `net_build()` (total stride 32). Timing of the one-pass path has not been measured; cost remarks are from input area and how the current scan batches tiles.

---

## 1. What we have now

The trained net is **image-level**:

1. `S×S` RGB goes through the stem and four stages. Last map at `S = 128` is **4×4×featC** (featC = 2048 at width 64, ResNet-50).
2. **Global average pool** collapses that map to one vector.
3. A fully connected layer emits **one logit**, or **logit + dx, dy** if the regression head is on.
4. `dx, dy` are in units of **`S/2` from that image’s centre**. At 128 that is ±64 px for a target at the crop edge. Pixels = prediction × `S/2`.

Live `--scan` does **not** feed the window to the net as one image. It:

1. Grabs **one capture**: the bounding box of the tile set, centred in the game window, every tile fully inside the client area.
2. Cuts that capture into **independent `S×S` tiles** and copies each into its own image slot.
3. Runs the **full network on every tile**. Batch is the tile count, at most **`SCAN_PASS` = 64** tiles per forward. Larger sets use several passes over the same capture. Max **1024** tiles.
4. A tile detects if probability ≥ `--threshold`. The **centre tile always exists and wins first**. After that, tiers are by squared tile-centre distance; inside a tier the smallest total offset (tile offset + in-tile prediction) wins, ties by probability. `--no-reg` uses highest probability in the tier and snaps to the tile centre.

So `--scan fullscreen` *covers* the full frame, but it is **many full forwards of 128×128 crops**, not one forward of the frame.

| `--scan` | How the grid is built | Tiles at 128 / 1920×1080 | Forwards |
|---|---|---:|---:|
| `1x1` (default) | Centre square only | 1 | 1 |
| `NxN` / `NxNh` | Square grid, step `S` or `S/2`, plus forced centre, duplicates removed | e.g. `3x3` = 9, `3x3,2x2` = 13, `5x5h` = 25 | 1 if ≤64 |
| `fullscreen` | `floor(W/S) × floor(H/S)` at step `S`, centred, plus centre if needed | **15×8 + centre = 121** | **2** (64+57) |
| `fullscreen-half` | `((W−S)/h+1) × ((H−S)/h+1)`, `h = S/2` | **29×15 = 435** | **7** |

Each tile is exactly the input the model was trained on. `--infer` of that crop and that scan tile should agree (batch-norm uses running stats). Adjacent tiles do **not** share convolution work. Overlapping layouts (`*h`, `fullscreen-half`) redo the overlapped pixels through the whole net again.

The current “full frame” command:

```
./resnet --live --weights rn_reg.bin --scan fullscreen
```

Tune with `--autotune --scan fullscreen --scan-window WxH`. Live re-resolves the grid when the window is found and on resize.

---

## 2. What one-pass full-frame detection means

Keep the **same convolutional backbone**. Do **not** global-average the last map. Put a small head on **every spatial cell** of that map.

At 1920×1080 the last map is about **60×34** (≈ 2040 cells). Each cell sits on a **32-pixel** grid in the input (total stride 32). Each cell would output:

- a logit (target present in this cell / nearby), and
- optionally `dx, dy` from **that cell’s centre**, not from the frame centre.

One forward of the captured frame produces the whole grid. Aiming then picks a cell with the same kind of rule as today (prefer near the crosshair / centre, then local offset), and:

`aim = cell centre + predicted offset`

This is the usual fully convolutional detector. It is **not** “unlock `--size` and run the current GAP+FC on a 1920×1080 image.” That would still emit **one** logit and **one** offset for the entire frame, and the target would be a tiny fraction of an image the head never trained on.

Important scale point: one-pass does **not** by itself handle a target that is much larger or smaller in *pixels* than the 128 training crops. The backbone’s notion of “what a target looks like” stays at the trained scale. One-pass mainly changes **how much of the window is covered in one forward**, and **how dense the decisions are**. A different target scale still needs scale augmentation or a pyramid.

---

## 3. Side-by-side

| | Current `--scan` | One-pass full-frame |
|---|---|---|
| Input to the net | Many independent `S×S` tiles | One `W×H` image (the capture / client area) |
| What the weights expect | Exactly the 128×128 training crop | Same backbone; **new spatial head** must be trained |
| Spatial step of decisions | `S` (fullscreen) or `S/2` (half-step) | **32 px** (last-map stride) |
| Decisions at 1920×1080, S=128 | 121 (fullscreen) or 435 (half) | ≈ **60×34 ≈ 2040** cells |
| Forwards per scan | `ceil(tiles / 64)` (2 or 7 for those two) | **1** (or several if the frame is split to fit VRAM) |
| Compute sharing between neighbours | None. Each tile runs stem + all stages from scratch | Yes. Convs run once over the frame |
| Seam / split target | Real problem on `fullscreen` (step 128). Half-step reduces it at 7× pass cost | Much finer grid; each cell’s receptive field is large, so an object is not “cut” the way a 128 tile is. Still needs the head trained for that |
| Offset meaning | From **tile** centre, units `S/2` (±64 px at 128) | From **cell** centre, typically a smaller range (e.g. around half a 32 px cell, or a bit more if several cells may claim the target) |
| Multiple targets | Each tile can fire; policy picks one tier/tile | Many cells can fire; need the same kind of “pick one” policy, plus optional NMS-style suppression of neighbours |
| Edge of the window | Every tile is a full 128×128 of game pixels inside the client area | The capture can still be fully inside. Cells near the border have **less context** on the outside than a 128 tile did (padding / valid border). Distribution shift vs training |
| Extra context on a full frame | Never seen; each eval is a 128 crop | Interior cells can see beyond 128 px if the receptive field allows. Weights never trained on that extra context |
| VRAM (rough) | Activations for **batch × 128×128**. Capped at 64 tiles per pass | Activations for **1 × W×H**. Early maps: 1920×1080 ≈ **2×** the pixel count of a 64×128×128 pass (64×128×128 = 1,048,576; 1920×1080 = 2,073,600). May need a smaller spatial chunk or a lower batch of “1” with extra care on SSBO limits |
| Agreement with `--infer` of a 128 crop | Yes, by construction for that tile | **No.** Different head, no GAP, different spatial support |
| Training status | Done | Backbone can start from current weights. **Head (and usually some fine-tune) is new work** |
| Code status | Implemented, tested (`--scan`, fullscreen, in-window guarantee) | Not implemented |

---

## 4. What would need to change to build one-pass

Roughly in the order it would have to be done. This is a design list, not a patch.

### 4.1 Network and weights

- **`net_build()` / `setup_net()`** must take runtime **`H, W`**, not only square `S`. Stem, pool and stages already compute `OH, OW` from `H, W` in the conv shaders; the C layout currently starts from `S×S`.
- Keep **GAP+FC as today’s path**. Add a second head: e.g. 1×1 conv (or a tiny 3×3) from `featC` → 1 or 3 channels per cell, producing maps of size `(last_H × last_W)`.
- **Weight file:** new flag for “spatial head” vs current `reserved[1]` (0 = class only, 1 = GAP regression). Backbone param layout can stay compatible so a 128 checkpoint still loads. The new head’s weights are extra. Decide whether BN running stats stay as-is or get updated during fine-tune.
- **Do not** treat “file says size 128” as “must run at 128” for this path. Record trained crop size separately from runtime frame size.
- **Loader / unpack:** today’s unpack is `N` slots of `S×S`. One-pass needs one (or a few) **full-frame** RGB8 buffers and an unpack that writes `1×3×H×W` (or a batch of spatial chunks).
- **Autotune / tune keys** today include `S` and `|B<batch>|fwd|<grids>`. A full-frame path needs keys by `H×W` (or scan-window) and head type, and must stay in eval BN (running stats), as live does now.

### 4.2 Training data and loss

Current `--csv` is one image + label + **one offset from the image centre** (normalised by `S/2`), plus `has_offset`. That matches GAP+FC.

For a spatial head, each training image must produce a **grid of targets** on the last map:

- Assign the target to the **cell whose centre is nearest** (and/or cells within a radius).
- That cell’s `dx, dy` = target position − cell centre, in a defined unit (pixels, or fraction of the 32 px step).
- Other cells are background (logit target 0). Mask the smooth-L1 so only “has target” cells train the offset, same idea as today’s `has_offset`.
- Horizontal flip must move the cell index and negate `dx`, as today’s offset flip does for the image centre.

You can **start from the existing 128 crops**: last map is 4×4, so this is a small grid. Then at inference the same head runs on 60×34. That is the cheap path. Caveat: on a 128 image every cell is near a border, so the head may not see “interior of a large frame” until you fine-tune on larger crops or full frames.

Optional later: train or fine-tune on full screenshots (or large random crops of them) so background cells and interior context match live. That is **not** required to *define* one-pass, and it is **not** the same thing as “the only option is train on larger images.”

Class imbalance will be harsher than today’s per-image BCE (many background cells). Expect to need the existing `pos_weight` idea, or hard-negative mining, at cell level.

### 4.3 Live inference

- Capture the region you want (full client area, or a large box still fully inside the window — keep the current in-window rule).
- One unpack, one (or few) forwards, read back the **H'×W'** logit/offset maps, not `NT` tile slots.
- Decode:
  - threshold per cell;
  - convert cell index → pixel centre (`origin + (i+0.5)*32` with the exact padding/stride the stem uses; must match `net_build`, not a guessed 32);
  - add in-cell offset;
  - apply the same **centre-first / nearest-tier / `--no-reg` snap** policy, now on cells instead of tiles.
- Overlay, ENEMY log, saved frames, `--dry-run` would show the acting **cell**, not a 128 tile. Tune/help/`-h` would need a new mode name so it is not confused with `--scan fullscreen`.
- Resize: rebuild spatial tensors when `W×H` changes (today only the tile list is rebuilt; the net stays `S×S` with batch ≤64).
- Memory: if a full 1920×1080 activation set exceeds SSBO / VRAM, split the frame into large overlapping **chunks** (e.g. 512–768), run the FCN on each, stitch cell maps. That is still far fewer full nets than 121×128 tiles, but it is no longer a literal single dispatch. Measure on the real GPU before promising “always one pass.”

### 4.4 What can stay

- Backbone architecture, trained 128 weights as initialization.
- Running-stat BN at live/infer.
- Threshold, mouse smoothing, confirm frames, overlay click-through, “never click,” in-window capture guarantee.
- `--scan` as the supported path until the spatial head is proven. Do not have to remove tiling.

### 4.5 Validation a reviewer would want

- On a 128 image, spatial-head training loss/metrics vs current GAP head (detection still works on the old distribution).
- Fixed test: cut known crops from a large frame, compare current `--scan` tile hits vs one-pass cells at the same places. They will **not** match bit for bit; they should agree on “target near here” after the head is trained.
- Border cases: target at window edge, target on what is now a `fullscreen` tile seam, odd window sizes.
- VRAM and SPS vs `--scan fullscreen` and `--scan fullscreen-half` on the same GPU and window.

---

## 5. Advantages of one-pass over the current system

1. **One (or few) forwards** to cover the window, instead of `ceil(tiles/64)` full-net passes. At 1920×1080 that is 2 passes today for `fullscreen` and 7 for `fullscreen-half`.
2. **Shared computation.** Neighbourhoods are not re-run from the stem for every tile. Overlap layouts pay the most today; one-pass does not need 435 independent 128 crops to get a half-tile step.
3. **Denser decisions.** Step 32 vs step 128 (or 64). Better for targets that would sit on a tile edge under `fullscreen`, without the SPS cost of `fullscreen-half`.
4. **Any frame size** at inference (above the ~32 px short-side floor, and within VRAM), without inventing a new `NxN` grid. The map grows with the image.
5. **Natural multi-target map.** The spatial grid is already a detection map; policy can still pick the nearest-to-centre cell, same idea as today’s tiers.
6. **Closer to “run the CNN on the full frame”** in the architectural sense, which tiling only approximates by repeating the trained crop.

## 6. Disadvantages of one-pass vs the current system

1. **Requires new training of the head** (and likely some backbone fine-tune). Current `--scan fullscreen` needs **no** new training and is already tested.
2. **Not the trained distribution.** Every current tile is a 128×128 crop like the dataset. Full-frame cells see different borders and, for interior cells, possibly more context than 128. Detection quality is an empirical question until measured.
3. **Current GAP+FC cannot be reused as-is.** Unlocking `h.size != n->S` and feeding the whole frame still gives one global prediction, which is the wrong model for “scan the frame.”
4. **Offset semantics change.** Today’s regression is “where in this 128 tile.” The new head is “where relative to this 32-stride cell.” Labels, loss, logs, and mouse conversion all change. Old 3-output checkpoints do not supply that head.
5. **VRAM / SSBO risk at full HD.** Spatial activations for the whole frame can exceed one 64-tile pass. May force chunked FCN, which complicates the “one pass” story and the live loop.
6. **Edge cells are weaker** than today’s guaranteed full 128 tile at the window border, unless you pad, crop a margin, or train on borders.
7. **Calibrated probabilities and `--threshold` (default 0.999)** may not transfer. Live behaviour (confirm frames, confidence scaling) would need re-tuning.
8. **More decode logic and new failure modes** (cell assignment, NMS, map alignment with pixel centres). Tiling is simple and already has `scan_pred.py` and in-window tests.
9. **Does not fix target scale.** A far-away tiny target or a huge close target still needs multi-scale data or a pyramid. One-pass is not a substitute for that.
10. **SPS is not guaranteed better** until profiled. Tiling at 64-wide batches on a GPU that likes large `N` and small spatial size might still be competitive with one large `H×W` and `N = 1`, especially on GCN-era cards vs RDNA. Measure on the 6900 XT / MI50 / 390X rather than assuming.

---

## 7. Practical recommendation

- **To cover the full frame today, with the current net:** `--scan fullscreen`. Add `,3x3h` (or similar) if seams around the crosshair matter and `fullscreen-half` is too expensive. No training, behaviour is understood.
- **To actually run the CNN once over the frame:** implement the spatial head (§4). Treat it as a **new inference mode** beside `--scan`, initialize from current weights, train the head on existing 128 crops first, then compare SPS and detection against `fullscreen` / `fullscreen-half` on the real window and GPU.
- **Do not** equate “one-pass” with “train the whole ResNet on larger images,” or with “feed the full frame into the current GAP head.”

---

## 8. Code anchors (current tree)

- Tile limits and passes: `SCAN_MAX_TILES` 1024, `SCAN_PASS` 64 (`resnet.c`).
- Network layout, GAP, FC: `net_build()`, `bn_init` (stats are `2×C`, not spatial), misc shader modes 2–3 (GAP + FC).
- Weight size lock: `load_weights()` requires `h.size == n->S`.
- Offset units: CSV / train log, “normalised by `S/2`”; infer multiplies by `n->S * 0.5`.
- Live scan: capture bbox of tiles, one slot per tile, `setup_net(..., BP)` with `BP ≤ 64`, tier rule in the live log.
- `--size` range already 32..16384; last map is 1×1 at `S = 32`.
