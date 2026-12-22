# k9slop.xyz

The site of k9slop, a Kubernetes viewer for macOS, served by GitHub Pages from `main`.
The app's builds are attached to this repository's releases as `k9slop.zip`; the page's
Download button points at the latest one.

- `index.html`: the page. `style.css` is the family's layout, the same copy as on slopcommander.xyz and
  slopviewer.xyz: keep them the same. `k9slop.css` is k9slop's own palette, from its icon.
- `img/`: screenshots, taken by the app's own scripted runs on a throwaway k3s cluster (the zoo of made-up
  trouble), and the icons.
- `fonts/`: JetBrains Mono (SIL Open Font License, `fonts/JetBrainsMono-OFL.txt`).
- `theme.js`: the dark / system / light switch in the menu bar, the same copy on all three sites.
- Each screenshot is there twice, for the page in light and in dark: `<name>.png` and its other theme, `<name>-light.png` or
  `<name>-dark.png`.
