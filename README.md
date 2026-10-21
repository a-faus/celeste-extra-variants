# Celeste Extra Variants browser launchers

Public launch page: https://a-faus.github.io/celeste-extra-variants/

This separate GitHub Pages project adds three launch buttons: Randomizer, Spring Collab 2020, and Mauve. It leaves the existing sites and repositories unchanged.

The launchers reuse each matching game's browser-local installation on the `a-faus.github.io` origin. They redirect the game's `Mods` directory to a new mode-specific OPFS folder and copy the installed mod ZIPs there before adding Extended Variant Mode. The game save directory is routed to the same `public-celeste-shared-v1/Saves` folder used by the existing a-faus pages. The mod folders are isolated; the save folder is shared. Only one Celeste mode should be open at a time.

Randomizer and Mauve receive the installed Extended Variant Mode 0.51.0 ZIP (Everest minimum 1.6531.0). The existing Spring Collab browser build is intentionally pinned to Everest 1.4607.0 for helper compatibility, so its button keeps and loads Spring Collab's included Extended Variant Mode 0.16.4 instead of inserting the newer incompatible package.

Saves remain on the current device/browser profile; they are not uploaded or synchronized across devices. First launch in a new browser profile may download a large game package. Use current desktop Chrome or Edge with storage and service workers enabled.

## Publishing

GitHub Actions deploys only `public-site/` to Pages. The launcher bundles and browser-runtime support files are included, but the large compressed game packages are fetched from the already-published a-faus asset hosts. Mauve and its declared helpers are fetched from their existing official download hosts. The small Extended Variant Mode 0.51.0 ZIP is included under its MIT license. No Celeste save files are included in the repository; saves remain in each player's browser storage.
