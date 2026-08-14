# text-buffer (Chevron)

**Required export:** `TextBuffer` (and its `File` / save / marker APIs).

Chevron: `src/text-editor.js`, `exports/chevron.js`. Nested `superstring` is
the monorepo `file:packages/superstring` (force-copied + Electron-rebuilt).

Privileged save uses `require('fs-admin').createWriteStream`. Chevron owns
fs-admin and overrides the nest to the same rebuilt pin.

Ships compiled `lib/` from the npm 13.18.6 tarball (git latest tag is v13.18.3).
