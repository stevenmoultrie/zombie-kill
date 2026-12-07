# Zombie Kill — GitHub Pages package

The complete game, packaged to play standalone outside Muse on GitHub Pages.
No build step, no server, no database — plain static files. Upload everything
below, keeping the folder structure exactly as-is, and the game plays in the
browser.

**Total package: 25 files, 47,142,862 bytes (~45 MB).**
The largest single file is 4,063,348 bytes (~3.9 MB) — well under GitHub's
100 MB per-file limit, so no Git LFS is needed.

## Files in this package

| File | Bytes | What it is |
| --- | ---: | --- |
| `index.html` | 397,766 | The whole game: page, HUD, and all game code |
| `.nojekyll` | 0 | Tells GitHub Pages to serve the files exactly as uploaded (no Jekyll processing) |
| `assets/three.min.js` | 865,452 | Three.js engine, including the GLTF model loader |
| `assets/weapons3d/pistol.glb` | 268,640 | Weapon model |
| `assets/weapons3d/revolver.glb` | 240,612 | Weapon model |
| `assets/weapons3d/assault-rifle.glb` | 631,260 | Weapon model |
| `assets/weapons3d/submachine-gun.glb` | 365,032 | Weapon model |
| `assets/weapons3d/pump-shotgun.glb` | 236,812 | Weapon model |
| `assets/weapons3d/sniper-rifle.glb` | 495,092 | Weapon model |
| `assets/weapons3d/rocket-launcher.glb` | 278,520 | Weapon model |
| `assets/weapons3d/hand-grenade.glb` | 139,412 | Weapon model |
| `assets/weapons3d/combat-knife.glb` | 122,248 | Weapon model |
| `assets/weapons3d/sci-fi-blaster.glb` | 187,868 | Weapon model |
| `assets/dogs3d/hound.glb` | 443,000 | Zombie dog model (appears from wave 5) |
| `assets/zombies3d/zombie-walker.glb` | 3,792,088 | Zombie model |
| `assets/zombies3d/zombie-woman.glb` | 3,683,832 | Zombie model |
| `assets/zombies3d/zombie-runner.glb` | 3,751,636 | Zombie model |
| `assets/zombies3d/zombie-crawler.glb` | 3,450,568 | Zombie model |
| `assets/zombies3d/zombie-brute.glb` | 3,170,080 | Zombie model |
| `assets/zombies3d/zombie-worker.glb` | 4,063,348 | Zombie model |
| `assets/zombies3d/zombie-nurse.glb` | 3,883,860 | Zombie model |
| `assets/zombies3d/zombie-soldier.glb` | 3,567,460 | Zombie model |
| `assets/zombies3d/zombie-office-worker.glb` | 3,702,176 | Zombie model |
| `assets/zombies3d/zombie-rotten.glb` | 2,733,156 | Zombie model |
| `assets/zombies3d/zombie-bloated.glb` | 3,435,880 | Zombie model |
| `assets/zombies3d/zombie-prisoner.glb` | 3,237,064 | Zombie model |

That is everything the game loads — nothing else is fetched. All sound is
synthesized in the browser (no audio files), all fonts are system fonts, and
the GORETHAX boss is built in code, so there are no other files to miss.
The game code itself is unchanged from the Muse version: same gameplay,
graphics, controls, waves, and zombies.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example `zombie-kill`). A public repo
   gets free GitHub Pages hosting.
2. Upload **all** of the files above to the root of the repository, keeping
   the `assets/` folders intact: `index.html` and `.nojekyll` at the top
   level, and `assets/three.min.js`, `assets/weapons3d/`,
   `assets/zombies3d/`, `assets/dogs3d/` inside `assets/`.
   Do not rename any file or folder — the game loads models by exact,
   case-sensitive path (e.g. `assets/zombies3d/zombie-walker.glb`).
   Note: the GitHub web uploader accepts at most 100 files per upload and
   can be slow with ~45 MB; uploading in two or three batches, or pushing
   with Git / GitHub Desktop, both work.
3. In the repository, open **Settings → Pages**.
4. Under "Build and deployment", set the source to **Deploy from a branch**,
   pick the `main` branch and the `/ (root)` folder, and save.
5. Wait a minute or two, then open the Pages address GitHub shows there
   (it looks like `https://<username>.github.io/<repository>/`). The game
   loads from that page — press **Start Shooting**.

## Notes

- The game must be opened over http/https (as GitHub Pages serves it).
  Opening `index.html` straight from a local folder (`file://`) will not
  work, because browsers block the model files from loading that way.
- Everything is referenced with relative paths, so the game works from a
  GitHub Pages project address with a repository name in the path, not
  just from a domain root.
- Model credits (also shown on the game's start screen): zombie and weapon
  models by vinish.dev (CC BY 4.0); hound model by bitkiln; GORETHAX boss
  design by Atahan3D (CC BY 4.0).
