# Screenshots

Real photographs of the app running on a phone. Not mock-ups, not renders — if a picture here was
not taken on a real phone, it does not belong in the README.

## What is in the repository

| # | File | Shows | Status |
| --- | --- | --- | --- |
| 1 | `01-setup.jpg` | The setup screen: how many home screens, and a picture for each | **In the README** |
| 2 | `02-page-grid.png` | The app's main screen | Not taken yet |
| 3 | `03-settings.png` | The settings sheet | Not taken yet |
| 4 | `04-home-page-1.png` | The real home screen, page 1 | Not taken yet |
| 5 | `05-home-page-2.png` | The same home screen, page 2 | Not taken yet |

## What each one still needed has to show

| # | File name | What to capture |
| --- | --- | --- |
| 2 | `02-page-grid.png` | The app's main screen: the grid of numbered page tiles with your photos in them, `WALLPAPER ACTIVE` at the bottom. This is the one that explains the app in a single glance, so make sure every tile has a picture and one of them shows the cyan `NOW` mark. |
| 3 | `03-settings.png` | Menu (top left) → the settings sheet, scrolled so **Check for updates** and **HOME SCREENS** are both visible. Shows the app is maintained and self-updating. |
| 4 | `04-home-page-1.png` | Your actual home screen on page 1, with icons. Not the app — the result. |
| 5 | `05-home-page-2.png` | The same home screen swiped to page 2, showing a clearly different wallpaper. Pick two pictures that look nothing alike, or the feature will not read. |

Take 4 and 5 back to back without changing anything in between: they are the pair that proves the
whole idea, and they only work as a pair.

## Taking them

Power + Volume Down together. They land in **Gallery → Screenshots**.

## Before you upload

- **Check what is in your notification bar and on your home screen.** Message previews, contact
  names, email addresses and app badges all end up in a public repository permanently, and git
  keeps them even if the file is deleted later. Turning on Do Not Disturb first gives a clean
  status bar.
- **Think about the photos themselves.** Family pictures on a public README are a choice, not an
  accident to discover later. Swapping in a few neutral pictures for the screenshots, then putting
  your own back, is a reasonable thing to do.

## Uploading

Easiest route, from the phone:

1. Go to **[the `docs/screenshots` folder](https://github.com/Dathaze20/Android-home-screen-widget/tree/main/docs/screenshots)**.
2. **Add file → Upload files.**
3. **Rename each file to the exact name in the table above.** The README links to those names and
   nothing else.
4. Commit.

PNG is preferred for new ones; a repository is a poor place for 8 MB screenshots, so let the
upload shrink anything much over 2 MB.

Each new one has to be added to the README by hand — a file sitting in this folder appears
nowhere by itself. That is deliberate: nothing is linked before somebody has looked at it.

## A note on metadata

`01-setup.jpg` had its EXIF stripped before it was committed. A screenshot carries the phone's
firmware build string, and sometimes more; the picture is the point, and the rest is not worth
publishing. Do the same with anything added here, or ask and it will be done on the way in.
