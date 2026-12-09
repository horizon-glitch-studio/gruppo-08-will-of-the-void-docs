# Player avatar asset library

The game provides a set of player avatar assets for profile selection. The current backend tree contains **14 distinct avatar identifiers**, from `avatar-01` to `avatar-14`, and five WebP size variants per identifier (96w, 160w, 240w, 320w, 640w): **70 image files** in total. These are size labels in the filenames; pixel dimensions and image quality have not been independently inspected in this handover.

## Locations

- [Backend — avatar image files](https://github.com/horizon-glitch-studio/gruppo-08-will-of-the-void-backend/tree/main/api/src/main/resources/static/avatars)
- [Backend — initial avatar seeding](https://github.com/horizon-glitch-studio/gruppo-08-will-of-the-void-backend/blob/main/api/src/main/resources/db/migration/V6__seed_avatars.sql)
- [Backend — replacement with WebP assets](https://github.com/horizon-glitch-studio/gruppo-08-will-of-the-void-backend/blob/main/api/src/main/resources/db/migration/V9__replace_avatar_assets_with_webp.sql)
- [Frontend — avatar picker](https://github.com/horizon-glitch-studio/gruppo-08-will-of-the-void-frontend/blob/main/src/play/components/AvatarPicker.tsx)
- [Frontend — avatar API](https://github.com/horizon-glitch-studio/gruppo-08-will-of-the-void-frontend/blob/main/src/shared/api/avatars.ts)

The backend is the delivery location for the actual images; avoid storing duplicate copies in this documentation repository. The frontend implements the selection interface. Creative asset production and technical integration are distinct contributions; record individual credits in the corresponding GitHub issue. Verify licensing and source master availability before commercial use.

Repository snapshot inspected: 9 December 2026. File presence and naming are verified from the Git tree, not live behaviour or attribution of creative authorship.
