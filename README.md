**English** · [Українська](README.uk.md)

# fish-school

A small school of fish made of rings swims around the screen. Click or tap anywhere and they all swim to that point for 2 seconds.

Plain HTML and Canvas in a single file. No libraries and no build step: Yarn is only used for the local dev server.

<p align="center">
  <a href="https://vakhula.github.io/fish-school/">
    <img src="fish.webp" alt="School of ring fish: open the live version" width="100%">
  </a>
</p>

**Live preview:** https://vakhula.github.io/fish-school

**Code:** https://github.com/VAKHULA/fish-school

**Inspired by:** [A simple procedural animation technique](https://youtu.be/qlfh_rv6khY?si=00ENn64RoiVAAJLo) by argonaut

```
index.html     the whole project: page, simulation and drawing
404.html       "page not found" page
fish.webp      looped animation for this README
package.json   dev server (five-server)
.nvmrc         Node.js version (26)
.nojekyll      tells GitHub to publish the files as they are
```

## How it works

- **Body:** each fish is a chain of 12 joints solved from the head back, with inertia and a bend limit: the thick front stays stiff, the thin tail is flexible.
- **Collisions:** fish don't swim through themselves, each other or the screen edges.
- **Behaviour:** each fish swims from one random point to the next, changes its pace at random and turns away from other fish and the edges.
- **Time:** the simulation runs at a fixed 60 steps per second, so it behaves the same on 60 Hz and 120 Hz screens.

## Settings

They are constants at the start of the script in `index.html`. The most useful ones:

| Constant | Value | What it changes |
| --- | --- | --- |
| `FISH_COUNT` | `6` | number of fish |
| `SCALE` | `0.25` | average fish size |
| `SIZE_VARIATION` | `0.2` | size spread, ±20% |
| `SPEED` | `12` | normal speed (scales with fish size) |
| `MIN_PACE`, `MAX_PACE` | `0.5`, `1.8` | slowest and fastest pace, as a share of `SPEED` |
| `CALL_STEPS` | `120` | how long fish swim to a click, in steps (60 = 1 s) |

## Dev server

Requires Node.js 26 and Yarn. With nvm, switch to the right Node.js version in the project folder:

```sh
nvm use
```

Install once:

```sh
yarn install
```

Then start it:

```sh
yarn dev
```

It opens `http://localhost:3000` and reloads the page every time you save a file.

## Publish

Once:

1. Create a public repository named `fish-school` on github.com and push the files:
   ```sh
   git init -b main
   git add -A && git commit -m "First version"
   git remote add origin https://github.com/VAKHULA/fish-school.git
   git push -u origin main
   ```
2. On GitHub, open Settings → Pages → *Deploy from a branch* → `main` → `/ (root)` → Save.

After that, publish every change with:

```sh
git add -A && git commit -m "Describe the change" && git push
```

If the repository has a different name or the site gets its own domain, change the `/fish-school/` links in `404.html`.

## Credits

- Motion: [Constraints](https://zalo.github.io/blog/constraints/) by zalo.
- Body widths and joint angle limit: [animal-proc-anim](https://github.com/argonautcode/animal-proc-anim) by argonaut, MIT License. The notice is at the end of `index.html`.
- Project structure: [github-pages-starter](https://github.com/VAKHULA/github-pages-starter).
