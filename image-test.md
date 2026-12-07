# Image storage test

This page checks that mDocReview renders repository images however Git stores
them. Each image below should appear as a picture, not as its caption text.

## Regular image (Git blob, under 1 MB)

![Blue banner reading "Regular Git blob"](docs/_images/regular-image.png)

## Large regular image (Git blob, over 1 MB)

GitHub's Contents API returns no inline content for a file over 1 MB, so this
image is fetched from the file's download URL instead.

![Image of a screen](sample-image1.png)

## Git LFS image

`.gitattributes` tracks `docs/_images/lfs-*.png` with Git LFS, so the repository
holds only a small pointer file and the image itself comes from GitHub's LFS
media host.

![Green banner reading "Git LFS object"](docs/_images/lfs-image.png)
