# @code.store/arcxp-sdk-ts

## 5.9.1

### Patch Changes

- 12ec813: Update uuid from 9.x to 11.1.1

  uuid before 11.1.1 is flagged by GHSA-w5hq-g745-h8pq. The SDK was not exploitable: it always passes a new 16-byte buffer to `v5`. The update removes the finding from security scanners.

  Generated Arc IDs do not change.

## 5.9.0

### Minor Changes

- 5afb7c0: Update node-html-parser from 7.x to 9.x

  This removes the vulnerable domutils 3.x from the dependency tree. The SDK now gets domutils 4.1.2 and css-what 8.1.0 through css-select 7.

  The public API does not change. HTMLProcessor and htmlToText output stays the same, except in a few edge cases where the old parser was wrong:

  - An unclosed `<p>` inside `<td>` no longer breaks the table structure.
  - An empty `href=""` is dropped. Before, it became the broken `href=""""`.
  - Empty attributes in `raw_html` are written as `alt` instead of `alt=""`. Both mean the same in HTML.
  - The text of `<textarea>` and CDATA blocks is kept as is in `htmlToText`.

  Some large HTML documents also parse much faster. In 7.x, parse time grew much faster than input size on some pages. One 4.6 MB page took about 3 minutes with 7.x and about 50 ms with 9.x.

## 5.8.0

### Minor Changes

- 101a0b4: Add Audio Center API with clips and playlists methods

## 5.7.0

### Minor Changes

- 73023f8: Migration Center: video imports default to `arcAdditionalProperties.video.transcoding: false`. When the field is not set, `postAns` now sends `false` for a video. Pass `true` to have Video Center re-encode the source into a rendition ladder; Arc charges extra for that encoding. With `false`, the stream is imported as-is, and Arc does not charge for importing progressive MP4 or HLS MPEG-2. The `useLastUpdated`, `importPriority` and `thumbnailTimeInSeconds` fields are now optional and no longer pinned to literal values.
- ea00f53: Site API: add getWebsite, putWebsite, setDefaultWebsite, hierarchy methods (getHierarchies, getHierarchy, getWebsiteHierarchies, putHierarchy, deleteHierarchy), website group methods (getWebsiteGroups, getWebsiteGroup, addWebsiteToGroup, removeWebsiteFromGroup) and getNavigation. Add `limit` to section listing params and paging fields to the links response.

  Site API fix: getSection, deleteSection and putSection now URL-encode the section id. Ids with spaces, apostrophes or a trailing space now resolve exactly. Before, a trailing space was dropped and the call hit a different id.

  Content API: add `published` to search and scan params.

## 5.6.0

### Minor Changes

- b1cd942: Add VideoCenter API with importVideo, deleteVideo, and updateVideoUrl methods

## 5.5.0

### Minor Changes

- 3ee4690: Add missing Authors API endpoints: getAuthor, createAuthor, updateAuthor, getConfiguration. Expand ListAuthorsParams with full filter support.

## 5.4.0

### Minor Changes

- Add all IFX endpoints

## 5.3.3

### Patch Changes

- downgrade ans version

## 5.3.2

### Patch Changes

- add blockElementTags to processors

## 5.3.1

### Patch Changes

- export XML properly

## 5.3.0

### Minor Changes

- XmlProcessor, tests, biome upd

## 5.2.0

### Minor Changes

- Site.deleteWebsite and Draft.deleteCirculation methods

## 5.1.8

### Patch Changes

- DraftAPI.deleteRedirect added

## 5.1.7

### Patch Changes

- Revert platform modules

## 5.1.6

### Patch Changes

- fix tests

## 5.1.5

### Patch Changes

- fix ArcSales, use platform

## 5.1.4

### Patch Changes

- add site to createEnterpriseGroup request

## 5.1.3

### Patch Changes

- Added SalesSDK of v2

## 5.1.2

### Patch Changes

- Added "site" param to Sales migration method

## 5.1.1

### Patch Changes

- fix retail types

## 5.1.0

### Minor Changes

- add DeveloperRetail api, types

## 5.0.3

### Patch Changes

- export CE types

## 5.0.2

### Patch Changes

- export author types, sort

## 5.0.1

### Patch Changes

- fix some type names

## 5.0.0

### Major Changes

- ESM + CJS, refactor structure, regenerate types, section utils

## 4.49.1

### Patch Changes

- fix GetStoryParams

## 4.49.0

### Minor Changes

- MigrationCenter.getRecentGroupIds added

## 4.48.0

### Minor Changes

- Add custom request function to ArcAPI

## 4.47.2

### Patch Changes

- add Draft.createDocument

## 4.47.1

### Patch Changes

- add Websked.getStatuses, MC.getRemainingTime

## 4.47.0

### Minor Changes

- add retries, update pnpm version

## 4.46.0

### Minor Changes

- add Identity.migrateBatchGenerator

## 4.45.0

### Minor Changes

- Add uploadImageStream method & Fix updateImage method in ArcProtoCenter

## 4.44.0

### Minor Changes

- add syndication and owner information

## 4.43.2

### Patch Changes

- MaybePromise for getPublicationDate and getDisplayDate

## 4.43.1

### Patch Changes

- GetSectionParams added

## 4.43.0

### Minor Changes

- ContentAPI.scan added

## 4.42.2

### Patch Changes

- add group_id to meta props

## 4.42.1

### Patch Changes

- fix searchtagsv2 params

## 4.42.0

### Minor Changes

- add searchTagsV2

## 4.41.0

### Minor Changes

- add parallel processing flag to HTMLProcessor

## 4.40.6

### Patch Changes

- fix meta fields

## 4.40.5

### Patch Changes

- add source_type to meta properties

## 4.40.4

### Patch Changes

- added Story.getMigrationMetaProperties

## 4.40.3

### Patch Changes

- set raw=true IFX.getLogs default params

## 4.40.2

### Patch Changes

- fix default text alignment

## 4.40.1

### Patch Changes

- fix polldaddy typo

## 4.40.0

### Minor Changes

- new types of content elements added

## 4.39.0

### Minor Changes

- new DocumentMapper methods added

## 4.38.0

### Minor Changes

- DraftAPI.getRevisions, DraftAPI.getRevision added

## 4.37.0

### Minor Changes

- IdGenerator class added

## 4.36.0

### Minor Changes

- add HTMLProcessor and HTMLUtils

## 4.35.0

### Minor Changes

- DraftAPI.getCirculations added

## 4.34.1

### Patch Changes

- fix mapper types and methods

## 4.34.0

### Minor Changes

- Added abstract ArcDocument, ArcStory and ArcImage classes

## 4.33.0

### Minor Changes

- video ans added, eslint replaced with biomejs

## 4.32.1

### Patch Changes

- IFX.generateDeleteIntegrationToken added

## 4.32.0

### Minor Changes

- IFX.deleteIntegration added

## 4.31.2

### Patch Changes

- fix ifx create and update methods input

## 4.31.1

### Patch Changes

- add types to IFX methods

## 4.31.0

### Minor Changes

- ArcAPI.Content.getStoriesByIds & ArcAPI.Websked.getEditionTimes

## 4.30.0

### Minor Changes

- websked get editions & get publication by id

## 4.29.0

### Minor Changes

- Draft.publishDocument method added

## 4.28.0

### Minor Changes

- update ans version, improve content elements

## 4.27.1

### Patch Changes

- fix updateDraftRevision url

## 4.27.0

### Minor Changes

- Draft.updateDraftRevision added

## 4.26.1

### Patch Changes

- upd lock file

## 4.26.0

### Minor Changes

- add ContentOps API

## 4.25.2

### Patch Changes

- add some params to getImages method

## 4.25.1

### Patch Changes

- add included_fields param in getStory

## 4.25.0

### Minor Changes

- new Author, Site, Tag methods

## 4.24.1

### Patch Changes

- Add next, count & previous fields in search response type

## 4.24.0

### Minor Changes

- PhotoCenter.updateImage added

## 4.23.1

### Patch Changes

- fix getPublishedRevision

## 4.23.0

### Minor Changes

- Draft.getPublishedRevision added

## 4.22.0

### Minor Changes

- Add tags api

## 4.21.1

### Patch Changes

- add pagination to the ArcMigrationCenter.summary

## 4.21.0

### Minor Changes

- CountRequest params added

## 4.20.0

### Minor Changes

- getGallery added

## 4.19.0

### Minor Changes

- add some galleries endpoints

## 4.18.1

### Patch Changes

- fix instagram reg exp

## 4.18.0

### Minor Changes

- Facebook socials utils

## 4.17.0

### Minor Changes

- createSocial content utils added

## 4.16.1

### Patch Changes

- fix base32-encode version

## 4.16.0

### Minor Changes

- batch of endpoints and ArcUtils

## 4.15.0

### Minor Changes

- GlobalSettings API added

## 4.14.2

### Patch Changes

- author_type added to AuthorANS. Upd pnpm and node

## 4.14.1

### Patch Changes

- Fix Section types

## 4.14.0

### Minor Changes

- Add soundcloud content element

## 4.13.0

### Minor Changes

- add redirect api

## 4.12.0

### Minor Changes

- IFX v2 bundle endpoints

## 4.11.0

### Minor Changes

- PhotoCenter.uploadImageANS method added

## 4.10.0

### Minor Changes

- get user by email && patch user profile

## 4.9.0

### Minor Changes

- get user data

## 4.8.0

### Minor Changes

- publication data and image data in photo center

## 4.7.0

### Minor Changes

- add signing service and extend websked

## 4.6.3

### Patch Changes

- Optimize image content element

## 4.6.2

### Patch Changes

- fix DetailReport type

## 4.6.1

### Patch Changes

- Improve ContentElements.quote

## 4.6.0

### Minor Changes

- added Site.getWebsites endpoint

## 4.5.1

### Patch Changes

- fix MigrationCenter types

## 4.5.0

### Minor Changes

- added get list authors

## 4.4.0

### Minor Changes

- added unpublishDocument, deleteDocument Draft endpoints, search Content endpoint

## 4.3.0

### Minor Changes

- new content elements added

## 4.2.1

### Patch Changes

- fix MigrationStatus type

## 4.2.0

### Minor Changes

- added Draft.createRedirect endpoint

## 4.1.1

### Patch Changes

- fix MigrationCenter.PostANS types

## 4.1.0

### Minor Changes

- added content api

## 4.0.1

### Patch Changes

- update migrate users payload

## 4.0.0

### Major Changes

- ArcSales.migrate accepts json

## 3.2.0

### Minor Changes

- bump

## 3.1.0

### Minor Changes

- added websked/createTask endpoint
  fixed migration-center types
