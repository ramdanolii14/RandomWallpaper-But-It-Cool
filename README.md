# RandomWallpaper But It's Cool

A small, hand-picked collection of wallpapers, organized into folders and available to download for free.

## Browse the collection

**[Open the wallpaper gallery](https://ramdanolii14.github.io/RandomWallpaper-But-It-Cool/)**

The gallery is a lightweight static website. It reads the repository's image files, groups them by folder, and lets visitors search, filter, preview, and download the original wallpapers.

## Features

- Browse wallpapers from every folder in the repository.
- Filter the collection by category.
- Search by filename or folder name.
- Preview images before downloading.
- Download the original image with one click.
- Responsive layout for desktop and mobile.
- No framework, build step, or third-party JavaScript dependency.

## Repository structure

```text
.
├── game/
├── nature/
├── no-idea-where-it-came-from/
├── index.html
├── .nojekyll
└── README.md
```

The gallery discovers folders automatically. Add an image to an existing folder or create a new folder and add images to it; the category will appear automatically.

## Supported image formats

- JPG / JPEG
- PNG
- WebP
- GIF
- AVIF

Files larger than 1 KB are included. Tiny placeholder or empty files are ignored.

## Run locally

No build tools or dependencies are required.

1. Clone this repository.
2. Open `index.html` in a browser.

An internet connection is required because the gallery loads the repository's file list and image files from GitHub.

## Deploy with GitHub Pages

This repository is ready to be published with GitHub Pages.

1. Open the repository's **Settings** tab.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, set the source to **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder.
5. Click **Save**.

GitHub will publish the site at:

https://ramdanolii14.github.io/RandomWallpaper-But-It-Cool/

Future commits to the `main` branch will update the published site automatically. The first publication may take a few minutes.

## Contributing

Add wallpaper files to a suitable folder. Keep related images together and use descriptive filenames when possible.

## Copyright

Wallpapers remain the property of their respective creators. Please check each image's source and usage rights before redistributing it or using it commercially.
