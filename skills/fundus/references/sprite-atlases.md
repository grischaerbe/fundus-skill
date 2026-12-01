# Sprite atlases

## Contents

- [Data model](#data-model)
- [Packing and scaling](#packing-and-scaling)
- [Presets](#presets)
- [Runtime](#runtime)
- [Renderer snippets](#renderer-snippets)
- [Troubleshooting](#troubleshooting)

## Data model

A sprite atlas packs `image` and `slice` assets into one or more page files. Other types cannot join atlases.

- **Content:** the atlas holds every asset whose `spriteAtlases` lists it. Set it with `fundus asset set <id> --sprite-atlases <a,b>`; the list is replaced, so read `asset show --json` first. `--sprite-atlases ""` clears it. Ingest commands have no such flag: ingest, then `asset set`.
- **Delivery:** manifest `M` delivers atlas `A` when `A.manifests` lists `M` (`fundus sprite-atlas set A --manifests M`). `M` then ships every page of `A`, and its module exposes `m.A` with all sprites under `m.A.sprites.<id>`. `manifest list --json` rows list `spriteAtlases`, and `deliveredBytes` includes the pages.
- **Standalone delivery is unchanged.** Manifest membership (`--manifests`) still ships the standalone proxy (`m.<id>`). An asset that is only in atlases has no standalone proxy (`proxy: null`). Being delivered more than once (as a sprite in two delivered atlases, or as a sprite and standalone) is a `duplicate-delivery` advisory.
- **Unassigned atlases** (in no manifest) are still built so the editor can preview them, and their pages are committed and checked, but nothing references or counts them.
- **Names:** camelCase like manifest names, unique (also in kebab form, which names the page files), and never equal to an explicit member id of a manifest that delivers the atlas. Every mutation that would create such a collision is rejected.
- **Cascades:** renaming an atlas rewrites asset memberships, and deleting it strips it from every asset and prunes its pages. Renaming or deleting a manifest updates atlas `manifests`. Host code reading `m.<atlas>` is not rewritten: find and update usages in the same task.

## Packing and scaling

Per-atlas settings (`create` and `set` flags): `--max-size <W>x<H>` (default 4096x4096), `--power-of-two`/`--no-power-of-two` (default off), `--padding` (2), `--extrude` (1), `--min-scale <1-100>` (100), `--preset` (`default`), `--manifests`, `--color`, `--emoji`.

Sprites are packed at their delivered logical size: slices after stretch compression, images after `targetWidth`. All sprites of an atlas share one scale. Fundus tries every scale from 100 down to `minScale`, takes the fewest pages, and among those the largest scale, so the scale drops only when it saves a page. Examples at 4096×4096, padding 2, extrude 1:

- **A, scale kept:** 5 sprites of 2000×2000 with `minScale 75` fit 4 per page at 100%. One page would need 68%, which is below 75, so the result is 2 pages at 100%.
- **B, scale saves a page:** the same sprites with `minScale 60` fit on 1 page at 68%, so every sprite ships at 68%.
- **C, oversized sprite:** a 5000×300 sprite with `minScale 100` fails as `sprite-too-large`. With `minScale 80` it fits at 81%, and *every* sprite in that atlas then ships at 81%. Move a large sprite to its own atlas or keep it standalone instead of lowering everyone's resolution.

Read the result with `fundus sprite-atlas show <name> --json`: `pages` (size, bytes, file), `scale`, `fillRate`, `pageBytes` against `standaloneBytes` (what the sprites would weigh as standalone proxies; an atlas can be larger), frames per sprite, warnings, and `error`.

## Presets

Pages are encoded with an atlas preset, not the sprites' standalone presets (changing those does not rebuild atlases). Presets have the image preset shape and merge over the built-in `default` (WebP, quality 82):

```ts
plugins: {
	spriteAtlas: {
		presets: {
			sharpUi: { format: 'png' },
			small: { format: 'webp', quality: 70 }
		}
	}
}
```

Preset names are in `fundus state --json` (`spriteAtlasPresetNames`). An unknown preset is a validation error.

## Runtime

Sprite entries keep `kind: 'image'` or `'slice'`, the asset `id`, and every existing field, plus `atlas`, `page`, `frame` (page pixels), `pageSize`, and `scale`. `width`/`height` (and a slice's `sourceWidth`/`sourceHeight`, insets, and `uncompressed*`) stay logical. `entry.src` is the **whole page**: never put it in an `<img>`.

```svelte
<script lang="ts">
	import { Image, Slice } from 'fundus';
	import { main } from '$lib/fundus/main.generated';
</script>

<Slice src={main.ui.sprites.buttonBg} style="width: 320px; height: 64px" />
<Image src={main.ui.sprites.iconA} alt="Settings" class="icon" />
```

- `<Image>` renders a sprite as a `<span>` with the frame as background (with `role="img"` for a non-empty `alt`). It defaults to the logical width, a host class can resize it, and the aspect ratio is kept. `<img>`-only attributes (`srcset`, `loading`, …) are ignored.
- `<Slice>` paints its cells from the frame; layout is unchanged.
- `manifest.preload()` loads every page of every atlas the manifest delivers.
- `retainEntry(sprite)` holds only that sprite's page (shared with other sprites on it); `source` is the decoded page. `retainEntry(m.ui)` holds every page; `source` is an array of pages by index, and a failed page releases the rest.
- `drawImage` and `drawSlice` draw the frame of a retained sprite.
- Helpers: `spriteFrame(entry)` (page URL, frame rect, page size, scale; non-sprites yield their whole image), `spriteUv(entry, { flipY })`, `sameSpriteSource(a, b)`, `toTexturePackerJson(atlas)`, and `isSpriteEntry(entry)`.

## Renderer snippets

Three.js, one page texture per sprite with offset and repeat:

```ts
import { retainEntry, spriteUv } from 'fundus';
import * as THREE from 'three';

const icon = main.ui.sprites.iconA;
const page = await retainEntry(icon);
const texture = new THREE.Texture(page.source);
texture.needsUpdate = true;
const { offsetX, offsetY, repeatX, repeatY } = spriteUv(icon); // flipY defaults to true
texture.offset.set(offsetX, offsetY);
texture.repeat.set(repeatX, repeatY);
```

Sprites on the same page can share one texture source: compare with `sameSpriteSource`.

Pixi, one spritesheet per page:

```ts
import { toTexturePackerJson } from 'fundus';
import { Assets, Spritesheet, Texture } from 'pixi.js';

const sheets = await Promise.all(
	toTexturePackerJson(main.ui).map(async (data, index) => {
		const page = await Assets.load<Texture>(main.ui.pages[index].src);
		const sheet = new Spritesheet(page, data);
		await sheet.parse();
		return sheet;
	})
);
```

Pixi treats the atlas scale as texture resolution and rounds frames to whole page pixels, so in a scaled atlas `texture.orig` can differ from the logical size by up to `1 / scale` px. Size sprites from `entry.width`/`entry.height` when exactness matters. Slice `borders` are logical pixels.

Phaser, one atlas key per page:

```ts
toTexturePackerJson(main.ui).forEach((data, index) => {
	this.load.atlas(`ui-${index}`, main.ui.pages[index].src, data);
});
// later: this.add.image(x, y, `ui-${main.ui.sprites.iconA.page}`, 'iconA');
```

Phaser ignores `meta.scale`, so in a scaled atlas a frame shows at page-pixel size: set the display size from the logical size (`image.setDisplaySize(entry.width, entry.height)`).

Canvas 2D:

```ts
import { drawImage, retainEntry } from 'fundus';

const icon = await retainEntry(main.ui.sprites.iconA);
drawImage(ctx, icon, 40, 50, 96, 96);
icon.release();
```

For a custom slice mesh, `sliceGrid` source edges are in logical source space; map them into the page with `frame.x + x · frame.w / sourceWidth` (likewise for y) and divide by `pageSize` for UVs.

## Troubleshooting

- **`sprite-too-large`** (error, fails `build`; other atlases still build): a sprite does not fit an empty page even at `minScale`. Raise `--max-size`, lower `--min-scale` (this scales every sprite in the atlas), or remove the sprite from the atlas.
- **`sprite-atlas-unassigned`** (warning): no manifest delivers the atlas. Add one with `sprite-atlas set <name> --manifests …`, or delete the atlas if it was a draft. Its sprites in no manifest also warn as `unreachable-asset`.
- **Reserved folder:** page files live in `<proxyDir>/sprite-atlases/`, so a top-level library folder named `sprite-atlases` (any case) is rejected. Use another name.
- **`duplicate-delivery`** (advisory, never fails `check`): the asset ships more than once. Usually drop its standalone manifest membership or one of its atlases; keep both only if the user wants it.
- **`sprite-atlas-page-missing` / `sprite-atlas-page-orphaned`:** run `fundus build --json` and commit the pages. Never edit or delete files under `sprite-atlases/` yourself.
