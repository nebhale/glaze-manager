# Changelog

## [1.12.12](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.12) · 2027-01-01

- Update FastAPI to 0.170.2.

## [1.12.11](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.11) · 2026-12-31

- Update Orval’s development dependency `js-yaml` to 4.3.3 to fix [CVE-2026-162278](https://github.com/advisories/GHSA-2xrw-5p2q-h55j).

## [1.12.10](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.10) · 2026-12-31

- Update FastAPI to 0.169.1.

## [1.12.9](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.9) · 2026-12-31

- Update TanStack Query to 5.109.0 and Orval to 8.57.0.

## [1.12.8](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.8) · 2026-12-30

- Update Radix Select to 2.5.3, TanStack Query to 5.108.11, and Orval to 8.56.0.

## [1.12.7](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.7) · 2026-12-29

- Update FastAPI to 0.168.5.
- Update Radix Select to 2.5.2 and TanStack Query to 5.108.10.

## [1.12.6](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.6) · 2026-12-28

- Update Lucide React to 1.96.0 and Vite to 8.4.6.

## [1.12.5](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.5) · 2026-12-25

- Update FastAPI to 0.168.4.
- Update Lucide React to 1.95.0, the Vite React plugin to 6.4.0, and Orval to 8.55.0.

## [1.12.4](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.4) · 2026-12-24

- Update Vite to 8.4.5 for frontend builds.

## [1.12.3](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.3) · 2026-12-23

- Update TanStack React Query and Query Core to 5.108.9.

## [1.12.2](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.2) · 2026-12-22

- Update FastAPI to 0.168.3 and python-multipart to 0.0.37.

## [1.12.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.1) · 2026-12-21

- Update FastAPI to 0.168.2, python-multipart to 0.0.36, and Ruff to 0.17.8.
- Update the uv container image from 0.13.15 to 0.14.0.
- Update Radix Select, TanStack Query, Lucide React, React Router, Playwright, React types, Orval, TypeScript, and Vite.

## [1.12.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.12.0) · 2026-12-17

- Find vessels that already have a Kilnfire link when importing another firing. Keep the bisque and glaze links, all photos, and the key photo on the same vessel.
- Open or unlink each Kilnfire piece separately. Unlinking keeps all photos and the other links.
- Fix taps on the vessel dropdown and search results in mobile Safari.

## [1.11.7](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.7) · 2026-12-14

- Update the uv container image from 0.13.13 to 0.13.15.
- Update FastAPI to 0.167.0, SQLAlchemy to 2.1.10, and Ruff to 0.17.7.
- Update Radix Select, TanStack Query, Lucide React, Playwright, Node.js types, Orval, and Vite.

## [1.11.6](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.6) · 2026-12-07

- Update FastAPI to 0.165.1 and mark glaze and vessel photo uploads as binary in the OpenAPI contract.

## [1.11.5](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.5) · 2026-12-07

- Update Lucide React to 1.87.0, Playwright to 1.65.2, the Vite React plugin to 6.3.1, Orval to 8.51.0, and Vite to 8.4.1.
- Update the setup-uv and setup-node GitHub Actions.
- Update uv in the container build from 0.13.10 to 0.13.13.

## [1.11.4](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.4) · 2026-12-03

- Update the frontend’s transitive cross-spawn dependency from 7.0.6 to 7.1.2.

## [1.11.3](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.3) · 2026-12-02

- Update uv from 0.13.9 to 0.13.10 in the container build.
- Update pillow-heif from 1.8.1 to 1.9.0 and httpx from 0.28.1 to 0.29.0.
- Update eight frontend dependencies, including TanStack Query 5.108.4, Lucide React 1.82.0, React Router 7.18.7, Vite 8.4.0, and Playwright 1.65.1.

## [1.11.2](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.2) · 2026-11-24

- Keep the title and connection indicators sharp below the iOS status bar when opening Glaze Manager from the Home Screen. The header stays visible while scrolling Settings.

## [1.11.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.1) · 2026-11-22

- Run the production image on Python 3.15 with updated backend dependencies, including FastAPI, SQLAlchemy, and Pydantic.
- Build the web app with Node.js 26, Vite 8, and TypeScript 7. Orval now generates the frontend models from the API schema.

## [1.11.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.11.0) · 2026-11-21

- Record an optional clay body between Name and Location when adding or editing a vessel. Type a new clay body or choose one suggested from earlier vessels.
- Search and sort vessels by clay body. The Vessels list and the vessel lists on glaze and jar details now show Clay Body in the former Location column.

## [1.10.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.10.1) · 2026-11-21

- Accept Photo Library JPEGs that contain auxiliary images, such as HDR gain maps, when uploading glaze or vessel photos. Preserve the primary photo with corrected orientation and generate the usual JPEG preview and thumbnail.

## [1.10.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.10.0) · 2026-11-18

- Show the vessels that use a jar’s glaze on the jar detail page. Jars of the same glaze share this list, and changing a jar’s glaze updates its vessels.
- Preview glaze, vessel, and Kilnfire photos in a same-page modal. Close the preview to return to the current record without losing your place.
- Keep headers, navigation, and editable content clear of phone screen cutouts and the home indicator in portrait and landscape.

## [1.9.2](https://github.com/nebhale/glaze-manager/releases/tag/v1.9.2) · 2026-11-15

- Declare Apple Home Screen app metadata explicitly and offer separate general-purpose and maskable icons in the web app manifest.
- Refresh touch-icon and manifest URLs so Safari requests the updated Home Screen icon metadata.

## [1.9.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.9.1) · 2026-11-15

- Use the app’s white jar icon on purple for Safari Home Screen shortcuts, browser favicons, and installed web apps.
- Launch installed web apps in a standalone window.

## [1.9.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.9.0) · 2026-11-15

- Record optional viscosity as free text between Cone and Classification when creating or editing a glaze. Instant autocomplete suggests saved values.
- Show viscosity in place of Product Line in the Glazes list, with sorting and search support.
- Let scales suggest viscosity values and include optional viscosity when creating a glaze and jar together. Existing glazes start with viscosity unset.

## [1.8.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.8.1) · 2026-11-13

- Each newly uploaded glaze or vessel photo becomes its key photo, replacing the previous selection. Use the star to select another photo at any time.
- Glaze pages offer key-photo controls only on glaze photos. Choose vessel key photos on the vessel page.

## [1.8.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.8.0) · 2026-11-13

- Connect a Kilnfire studio with renewable session tokens, without storing login credentials. Compact connection status shows both the studio and Kilnfire.
- Import Kilnfire pieces and their photos into new or existing vessels. Browse searchable image tiles newest first, archive unwanted candidates, and restore them later.
- Imported vessels show a read-only Kilnfire link below Glazes. Unlinking or deleting a vessel returns its piece to the import candidates while retaining local photos when unlinking.
- Choose key photos with star-only controls across glazes and vessels. ID columns expand to show their full numbers.
- Includes remembered list sorting and the recent glaze picker and key-photo improvements.

## [1.7.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.7.1) · 2026-11-12

- Vessel and jar glaze pickers show the glaze name with a subdued product code to its right, matching the glaze list. The vessel picker no longer includes the manufacturer.

## [1.7.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.7.0) · 2026-11-12

- Scale option lists fit as many choices as possible into each 4 KiB page. Scales can request jar details with the list for immediate selection.

## [1.6.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.6.0) · 2026-11-11

- A scale can create an untagged jar and save its first weigh-in together. The jar can be linked to an NFC tag later.

## [1.5.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.5.0) · 2026-11-07

- A connected scale can look up jars by number, browse catalog choices, and create a jar, link its tag, and save the first reading together. Retrying the same setup returns the original result.
- Scales can record a reading for a manually selected jar.
- Manufacturer is optional when creating or editing a glaze. Existing manufacturer assignments are preserved during upgrade.

## [1.4.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.4.0) · 2026-11-07

- Clear a linked NFC tag from Jar details. The confirmation shows the tag ID, glaze name, and jar number.
- Container weights are labeled **Weight (g)** when adding or editing a container in Settings.

## [1.3.2](https://github.com/nebhale/glaze-manager/releases/tag/v1.3.2) · 2026-11-07

- When adding or editing a jar, the glaze dropdown shows the glaze name and product code, such as Honey Flux (PC-17). Glazes without a code show only their name.

## [1.3.1](https://github.com/nebhale/glaze-manager/releases/tag/v1.3.1) · 2026-11-05

- Vessel glaze notes now use “3 coats” as the example. The vessel photo upload tile shows a camera icon and retains its accessible label.

## [1.3.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.3.0) · 2026-11-05

- Track pottery vessels by permanent number, name, location, and photos. Record each glaze application with an optional note and revisit archived pieces.
- Browse vessel photos alongside glaze reference images and follow them back to the finished piece.
- Delete unused glazes and manufacturers. Linked records identify what needs to be reassigned or removed first.

## [1.2.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.2.0) · 2026-11-05

- Record an optional cost in US dollars for each jar. The Cost field appears between Location and Notes when adding or editing a jar. Existing jars start with a blank cost.

## [1.1.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.1.0) · 2026-11-05

- Sort the Glazes list by Name or Product Line in either direction. Search results use the same order, and opening a glaze or reloading keeps your selection. Glazes without a product line appear last when sorting by Product Line.

## [1.0.0](https://github.com/nebhale/glaze-manager/releases/tag/v1.0.0) · 2026-11-04

First stable release.

- Track individual jars by glaze, container, shelf location, and permanent jar number.
- See net glaze weight, last use, and low-stock warnings in a desktop or mobile inventory.
- Record a manual gross weight or accept confirmed NFC scale readings with retry protection.
- Manage glaze photos, cone values, manufacturers, and reusable containers.
- Archive and restore jars, or confirm permanent deletion.
- Self-host on AMD64 or ARM64 with Docker Compose and a persistent SQLite and media volume.
