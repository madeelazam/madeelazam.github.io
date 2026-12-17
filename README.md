# Personal website – Muhammad Adeel Azam

Source of my portfolio site, published with GitHub Pages at **https://madeelazam.github.io**.

The site is a single HTML file with no build step: edit, commit, and it is live in about a minute.

## How to edit

All text, projects and publications are in the `SITE` block near the top of `index.html`
(look for `EDIT YOUR CONTENT HERE`). To add a project, copy one `{ ... }` block in `projects`
and change the fields.

## Project pages

Every project has its own page, for example `#/project/stereo-3d`. The page is built from the
same project block: the first media item becomes the large header image or video, and the rest
appear under "Figures and videos". For a longer write-up, add a `details` block to the project
(see the stereo 3D project for an example): `overview` paragraphs, `sections` with bullet points,
and `references`. Projects without `details` show their summary instead.

Optional media settings: `loop: true` plays a video silently on repeat (like a GIF);
`wide: true` makes a figure span the full width of the page.

## Where media files go

| Put this file | Shown in |
|---|---|
| `assets/profile.jpg` (square, about 600 × 600 px) | Portrait at the top |
| `assets/Muhammad_Adeel_Azam_CV.pdf` | CV buttons |
| `assets/perfuseai/app-overview.png`, `assets/perfuseai/demo.mp4` | PerfuseAI |
| `assets/segment-plus/segmentation.png`, `assets/segment-plus/video.mp4` | SegMENT-Plus |
| `assets/yolo-detection/video.mp4` | YOLO detection |
| `assets/informative-frames/examples.png` | Informative frames |
| `assets/sr-yolo/figure.png` | Super-resolution YOLO |
| `assets/flim/margins.png` | FLIm |
| `assets/stereo-3d/reconstruction.mp4` | Stereo 3D |
| `assets/pathology/spatial-cover.jpg`, `assets/pathology/spatial-figure1.jpg` | Spatial transcriptomics |

A missing file shows a blue placeholder, so the site never looks broken.

**Videos:** GitHub rejects files over 100 MB, and large videos make the site slow.
Keep each `.mp4` under about 25 MB (H.264, 720p, 30–60 s). For longer videos, upload to
YouTube (unlisted is fine) and use `{ type: "youtube", id: "VIDEO_ID", caption: "..." }`.

**Patient data:** only publish figures and videos that are already in your published papers
or that your PI and the hospital have approved. Remove any patient identifiers from frames.
