# Quad-Explorer

**A Voxel-Centric Autonomous 3D Exploration System for Quadrupedal Search and Rescue in Complex Environments**

[Project website](https://zhechen003.github.io/Quad-Explorer/)

This repository currently hosts the project website, an overview film, six real-world building experiment videos, and a vision-assisted search-and-rescue video. The exploration source code will be added in a future release.

## Website

The website is in `website/`. GitHub Actions publishes only this directory to GitHub Pages when it changes on `main`.

To preview locally, run the following command from the repository root and open <http://localhost:8000>:

```bash
python3 -m http.server 8000 --directory website
```

Edit `website/index.html` for page content, `website/style.css` for styling, and `website/script.js` for video playback behavior. Videos are in `website/video/`, and images are in `website/assets/`.

Inline players load the smaller videos in `website/video/preview/` on click. Entering fullscreen switches to the original 2560 × 1080 video; exiting returns to the smaller inline version, preserving playback position and playing/paused state. The Original 1080p links also open the full-resolution versions in `website/video/`. When replacing experiment videos, update both versions and their content-versioned URLs in the page.

The page includes the paper title, authors and affiliation, resource tags, and the system pipeline. The arXiv tag links to https://arxiv.org/abs/2612.20830; the Bilibili tag links to https://www.bilibili.com/video/BV1RXC1z1EBt/. Building numbers and displayed metrics follow the manuscript: 1 Longbin Building, 2 Xia Yuan, 3 Dong Zhong Yuan, 4 Dong Xia Yuan, 5 Chen Rui Qiu Building, and 6 Pu Yuan. Existing video filenames retain their original numbering; use the page order for the paper numbering. The building videos have updated burned-in sidebars and matching posters.

The overview and search-and-rescue films play the supplied full-resolution files directly. The pipeline image opens at full size when clicked.
