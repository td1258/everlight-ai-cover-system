# CHANGELOG

## 2026-07-01

### Changed

- Updated the default illustration finish from hand-drawn paper texture to smooth digital editorial illustration.
- Added explicit bans for pencil texture, sketch shading, watercolor wash, faded ink, aged paper grain, visible paper fibers, and vintage notebook effects.
- Updated prompt rules to prefer clean flat color, crisp edges, polished surfaces, and controlled soft shadows.

### Reason

- Generated covers were drifting into a faded pencil/paper texture style, while the desired direction is smoother, cleaner, and more polished.

### Impact

- Future image prompts should produce less pencil-like fading and more smooth editorial illustration.
- Existing layout, brand name, side categories, and copywriting rules remain unchanged.

### Validation

- Skill validation passed.
- Forward image-generation test produced a smoother digital illustration with cleaner edges and less pencil/paper fading.

## 2026-06-30

### Added

- Created `everlight-ai-cover-system` Codex skill.
- Added Everlight AI default brand configuration:
  - `Everlight AI`
  - `FOR A SLOWER WISER YOU.`
  - `成长&自我`
  - `心理&认知`
  - `社会观察`
  - `拾光阅览室`
- Added layout, copywriting, and prompt reference files.
- Added skill UI metadata and SVG icon.
- Added repository README for public GitHub publishing.

### Reason

- Convert the tested Xiaohongshu editorial cover workflow into a reusable, maintainable Codex skill.

### Impact

- Future cover tasks can reuse a stable structure instead of rebuilding prompt rules manually.
- The skill avoids copying the reference account masthead and uses the user's own Everlight AI brand system.

### Validation

- Pending local skill validation after file creation.
