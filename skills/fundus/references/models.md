# 3D models

## Contents

- [Ingest](#ingest)
- [Presets](#presets)
- [Threlte components](#threlte-components)
- [Preview scenes](#preview-scenes)
- [Render](#render)

## Ingest

A `.glb` ingests as a `model` asset; `--type` is not needed. Only binary glTF is accepted: pack a `.gltf` with its buffers and textures into a `.glb` first (for example `npx @gltf-transform/cli copy in.gltf out.glb`). Figma cannot create models.

```bash
fundus asset ingest ./exports/helmet.glb --manifests main --json
fundus asset set helmet --parameters '{"preset":"ktx2","previewScene":"pedestal"}' --json
```

Parameters are `preset` (a preset name) and optional `previewScene`: a configured scene name, `null` for none, or absent for `plugins.model.defaultPreviewScene`. The preview scene only stages the model in the editor and never changes the proxy. A scene name the config does not define is written but reported in `issues`, in the asset's `warnings`, and as a `parameter-mismatch` warning in `check`, like an unknown preset (which additionally fails processing): read the names from `state` (`model.previewScenes`, `presetNames.model`).

The manifest entry is `{ id, kind: 'model', src, byteSize }`; `src` is the compressed `.glb` proxy.

## Presets

Presets live under `plugins.model.presets` in `fundus.config.ts` and merge over the built-ins:

| Built-in | Geometry | Textures |
| --- | --- | --- |
| `default` | Draco | WebP, max 2048 px |
| `meshopt` | meshopt | WebP, max 2048 px |
| `ktx2` | Draco | KTX2 ETC1S, max 2048 px |
| `lossless` | none | kept as authored, no scene cleanup |

```ts
plugins: {
	model: {
		presets: {
			small: { geometry: 'draco', textures: 'webp', textureQuality: 70, textureMaxSize: 1024 },
			hq: { geometry: 'meshopt', textures: 'ktx2', ktx2Mode: 'uastc' }
		}
	}
}
```

- `geometry`: `none`, `draco`, `meshopt`, or `quantize`. Draco and meshopt need decoders at run time.
- `textures`: `keep`, `webp`, `avif`, `png`, `jpeg`, or `ktx2` (`ktx2Mode` `etc1s`, the default and small, or `uastc`, high quality). `textureQuality` is 1–100 for webp/avif/jpeg; `textureMaxSize` caps both edges.
- `simplifyRatio` (0–1) keeps roughly that fraction of vertices. Simplification stops at a small deviation (`simplifyError`, default 0.001) to keep the shape; raise it, e.g. to 0.05, to actually reach a low ratio.
- `optimize: false` keeps the node hierarchy and names exactly as authored (no dedup, instancing, flattening, joining, or pruning). Keep it when host code looks nodes up by name.
- KTX2 encoding is slow (seconds per 2048 px texture), so the first `build` after choosing it takes a while.

Editing a preset reprocesses every asset that uses it (see [Build and check](cli.md#build-and-check)); `components` and `previewScene` never do. In the editor, "Compare" shows the raw file or any other preset beside the current one with linked cameras, without changing the asset: suggest it to the user for choosing a preset by eye.

## Threlte components

A preset with `components` makes Fundus run the `@threlte/gltf` CLI on each compressed proxy and write one Svelte component per asset (`helmet` → `Helmet.svelte`):

```ts
plugins: {
	model: {
		presets: {
			default: {
				geometry: 'draco',
				textures: 'webp',
				components: { path: './src/lib/models', types: true, shadows: true }
			}
		},
		// Where the host serves the decoders; ktx2 is required when a components preset uses KTX2.
		decoderPaths: { draco: '/draco/', ktx2: '/basis/' }
	}
}
```

- Options map to the CLI's flags: `types`, `keepNames`, `keepGroups`, `meta`, `shadows`, `printWidth`, `precision`, `isolated`, `suspense`. `preload` is rejected: preload the manifest instead.
- Compression options belong to the preset only. Fundus wires the Draco, meshopt, and KTX2 loaders each proxy needs.
- Components load their model through `retainEntry`, so a model a preloaded manifest holds is not fetched again.
- Components are derived: never edit them; `build` regenerates them and removes those whose asset no longer uses a components preset, also from directories that left the config. Copy one to a host file under another name to customize it: Fundus refuses to overwrite a file it did not generate.
- Fundus lists the generated components in `model-components.generated.json` in `manifestsDir`; commit it with them and never edit it.
- Host apps need `@threlte/core`, `@threlte/extras`, and `three` installed, and must serve the decoders at `decoderPaths` (omitted Draco uses Google's CDN).

## Preview scenes

Preview scenes stage models for editor thumbnails and the detail view; they are never delivered. Each is a `.ts`, `.mts`, `.js`, or `.mjs` module that builds the scene with three.js:

```ts
// fundus.config.ts
plugins: {
	model: {
		previewScenes: { pedestal: { module: './assets/preview-scenes/pedestal.ts' } },
		defaultPreviewScene: 'pedestal'
	}
}
```

```ts
// assets/preview-scenes/pedestal.ts
import type { PerspectiveCamera } from 'three';
import type { CreatePreviewScene } from 'fundus/preview-scene';

export const createScene: CreatePreviewScene = async ({ loadGLTF }) => {
	const { scene } = await loadGLTF(new URL('./pedestal.glb', import.meta.url));
	return {
		scene,
		parent: scene.getObjectByName('AssetAnchor'), // the model becomes its child
		camera: scene.getObjectByName('ShotCamera') as PerspectiveCamera, // fixed shot
		orbitTarget: scene.getObjectByName('orbit-target') // optional: orbit the camera around it
	};
};
```

- `createScene({ renderer, loadGLTF })` returns `{ scene, parent?, camera?, orbitTarget?, dispose? }` and runs once per preview, so it must build fresh objects. `loadGLTF` has Fundus's decoders.
- Without `camera`, Fundus frames the model and the detail view orbits it; with one, the view is fixed unless `orbitTarget` is set.
- A returned `THREE.Scene` supplies its own `environment` and `background`; otherwise a studio environment lights the model.
- Load files with `new URL('./file', import.meta.url)`, from the module's directory or its subfolders only; `..` is refused.
- The Fundus server bundles the module with esbuild; `three` is the editor's instance, and `three/addons/*` resolves from the host, which needs `three` installed.
- Scene types come from `fundus/preview-scene` and need `@types/three` in the host; `fundus/config` does not.
- A missing module fails config loading. A module that fails to bundle or run only shows its error in the editor and never affects `build` or `check`: it runs in the editor's browser, not in the CLI.

## Render

Preload the manifest that holds the model, then render it with its generated component or with three.js:

```svelte
<script lang="ts">
	import { Canvas } from '@threlte/core';
	import Helmet from '$lib/models/Helmet.svelte';
</script>

<Canvas>
	<Helmet />
</Canvas>
```

Without components, `new RetainedEntry(main.helmet)` (or `retainEntry`) gives an object URL in `source`; load it with a `GLTFLoader` that has the decoders the preset needs (`DRACOLoader`, `setMeshoptDecoder`, `KTX2Loader`). Budget delivery by `byteSize`, but GPU memory also grows with uncompressed texture size: prefer `textureMaxSize` and KTX2 for texture-heavy models on mobile.
