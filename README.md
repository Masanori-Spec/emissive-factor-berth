# EmissiveFactorBerth

[配布ZIPをダウンロード](./EmissiveFactorBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Exact extension folding for a restricted set of static, self-contained glTF
2.0 binary (GLB) decorative meshes.

Some loaders ignore KHR_materials_emissive_strength and display only the
core emissiveFactor. Where the product is strictly representable in the
core range, this utility folds that extension into the core material.
It retains BIN bytes and unaffected JSON fragments, and provides an exact
inverse receipt. It is not a general-purpose GLB validator, HDR compressor,
lighting simulation, or arbitrary extension converter.

日本語（配布ZIP内: README.ja.md）

## Compatibility example

A normal synthetic triangle uses core emissiveFactor [0.25,0.125,0.375]
and extension emissiveStrength 2. VTK 9.3.1 reports its installed loader
does not support the extension and returns the original core vector.
A separately generated ordinary core reference [0.5,0.25,0.75] is
imported with that expected vector. The original is a valid extension
asset; omission of optional extension behavior is the observed loader
difference.

The Khronos extension defines a multiplier for the core emissive value.
When no texture is present, folding the exact product into core factor
is an established algebraic operation wherever that product is within
[0,1]. General loaders can already support the extension, and many
asset pipelines can manipulate materials. This utility is deliberately
narrower: bounded binary32-exact folding, locally spliced JSON, unchanged
internal geometry BIN, explicit HOLD conditions, and original JSON
reconstruction. HDR values do not become SDR approximations.

## Run

Python 3.10+ standard library. Offline, no account, API or paid runtime.
Use new paths for outputs.

~~~sh
python3 emissive_factor_berth.py normalize \
  examples/verification/case-05-source.glb normal.glb receipt.json
python3 emissive_factor_berth.py restore normal.glb receipt.json original.glb
~~~

Unsupported or uncertain inputs produce HOLD, exit status 2, before
creating a semantic candidate. Existing output paths are never overwritten.
Keep the receipt with the candidate. If an I/O failure interrupts the two
individual writes, inspect destinations and use new paths.

## Exactness

For each target material let f be its explicit core emissiveFactor vector
and s the extension's nonnegative strength (default 1). For each channel,
compute p=f*s using exact rational arithmetic. The source channels, s,
and the resultant p must be exactly representable as finite IEEE binary32
values, and p must be in [0,1]. E.g. 1/8 × 2 is accepted, whereas 0.1 as
a mathematical decimal is not an exactly representable binary32 source;
two exact dyadic inputs whose product needs additional binary precision
also HOLD. This intentionally excludes values that would require rounding.

The resulting p values replace the former individual numeric tokens.
Only the represented extension members and global declaration(s) are
removed. The other JSON member contents and original lexical fragments
remain as supplied, excluding whitespace and punctuation required by
removal and GLB padding. The BIN chunk (including header and padding)
is retained byte-for-byte. The original full JSON chunk is saved in
a SHA-256-checked receipt, from which the entire original GLB can be
restored and the forward transform reproduced.

This establishes the exact material multiplication semantics, not
rendered-pixel equality across tone mapping, lighting, graphics drivers,
or different engine conventions. It is not a guarantee of physical light
intensity or blooming. The target is synthetic decorative assets.

## Supported subset

- GLB version 2, one UTF-8 JSON chunk and one BIN chunk, one embedded
  buffer without URI. File limit 12,000,000 bytes, JSON limit 2,000,000;
  bounded token/array sizes and depth. No duplicate JSON members.
- glTF 2.0 scene0, one scene, named or unnamed direct mesh-root nodes.
  Triangle primitives with POSITION, optional unit NORMAL and unsigned
  scalar indices, no children, node transforms, animation, skins, morph
  targets, cameras, other scene objects or unknown fields.
- Explicit aligned, bounded, finite float VEC3 geometry and supported
  scalar indices; no sparse or interleaved buffers. POSITION min/max
  present and consistent with actual samples. Shape content is not changed.
  Schema integer fields use lexical integers (e.g. 3, not 3.0/3e0).
- Opaque simple materials, scalar base/metallic/roughness factors,
  optional emissiveFactor, doubleSided/name. No textures or unknown extras.
  Target material must explicitly declare emissiveFactor, only the
  selected extension, no extension extra fields, nonnegative strength
  at most 1024, and all values/products satisfy exactness.
- Root extensionsUsed is exactly this extension. extensionsRequired
  absent or exactly this extension. At least one target.
  Non-target materials remain unchanged.
- No external files, additional extension types, arbitrary metadata,
  untrusted unknown fields, high dynamic range products or physical/
  industrial use cases. This is not a sanitizer or a general validator.

## Verification

The independent GLB writer/reader and rational-coordinate/material oracle
covered:

- 1,224 GLBs, 3,660 materials, 2,836 folded, 824 non-target unchanged;
  8,508 components with exact-rational product agreement.
- 608 required-extension declarations handled; 78,624 BIN bytes retained,
  12,228 unaffected lexical member fragments checked, 2,453,860 exact
  original bytes restored, 2,340,964 original JSON bytes preserved in receipts.
- 35 input HOLD and 8 receipt/candidate HOLD cases. Includes a case where
  two independently exact binary32 inputs have a product that is not an
  exact binary32 value; no clipping or rounding. Integer lexical constraints
  are also tested independently.

The actual Blender 4.3.2 importer loaded 24 ordinary core candidate/reference
pairs (48 loads, 120 materials and 120 triangle faces). All 360 components
matched the independent exact product when inspecting the Principled BSDF
emission Color × Strength. Imported geometry matched pairwise; no sound
datablocks, GPU render or physical-light measurement were used.

The VTK preflight above is separate. An initial formal suite encountered
integer-like decimal JSON in its independently generated reference and the
VTK process reported invalid accessor/bufferView values and exited 139.
That native path was stopped without retry or crash investigation; no
formal VTK success counts are reported. The reference writer used for the
successful Blender suite retains generator integer types, and the scope
conservatively rejects non-integer lexical forms for schema integer fields.
VTK is not part of the final replay.

Reproduce using optional Blender 4.3.2:

~~~sh
sh tests/verify_release.sh replay
~~~

All examples are generated abstract triangles, no external artwork, audio,
private data, physical or industrial assets. See evidence（配布ZIP内: docs/evidence.md）.
MIT license.
