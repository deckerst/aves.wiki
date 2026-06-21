### Is there a FAQ?

Yes!

## App

### Is Aves a file manager?

No. Aves is a gallery app, not a file manager app. The difference is important when it comes to user permissions and how the app can access files. As a gallery app, Aves can only access media content that is publicly available on your device, and nothing else.

### What are the differences between `Aves` and `Aves Libre`?

You can compare versions [here](https://github.com/deckerst/aves/wiki/App-Versions).

### What are the shaders bundled with some versions of the app?

Normally, when users install and launch the app for the very first time, shaders are compiled as needed (for animations, transparency, etc.) and it can look janky because performances take a hit. By precompiling and bundling shaders, the first launch is smoother.

If the bundled shaders are incompatible with the user's device, it shouldn't matter, in theory. In practice, it can prevent launch in rare edge cases. Also, bundled shaders raise issues for people using hardened memory allocation for extra security (e.g. with GrapheneOS).

## Metadata

### What's in a date?

> A rose by any other date would not be sorted as well

A media item can have many dates: `Exif date`, `Exif original date`, `Exif digitized date`, `file created date`, `file modified date`, other dates in XMP, video streams, etc.

In general Aves prefers well declared metadata, and falls back to file properties only when metadata is missing, because file properties are easily lost and semantically weak. Also, [Aves is not a file manager](#is-aves-a-file-manager), so it does not have low-level access to files, and their properties like the `file modified date` is not under control. File properties may change when renaming or moving media items, for example.

You can check whether your media items have a metadata date by opening one in Aves, checking its `Info` page, looking for dates in Exif, XMP, etc.

When handling media items that lack a metadata date, Aves will suggest to "save item dates before proceeding". This will save the current `file modified date` as a metadata date (Exif or whatever is supported by the media format) before other modifications.

## Collection

### Can Aves display media inside hidden folders?

No. Media inside hidden folders is not publicly available media content. It can be accessed by file manager apps, but [Aves is not a file manager](#is-aves-a-file-manager).

### How to hide media in Aves?

"Hiding" in Aves means that the hidden media are not shown within the app, but they are still visible to other apps that have access to the device storage. This kind of hiding is different from [hiding at the OS level](#can-aves-display-media-inside-hidden-folders). This is also different from using vaults, which not only hide media by default in Aves but also make them inaccessible outside Aves.

Aves leverages filters to hide media. So users can hide items by tag, by rating, by path, by day of the week, etc. To hide media, there are several ways:
- on the `Albums` page (and similar pages like `Tags` and `Countries`), select albums with a long press, then in the top right menu select `Hide`,
- on the `Explorer` page, browse to a specific path, then in the top right menu select `Hide`,
- on various pages (like `Search`, `Info` and `Stats`), you can long press on filter chips and select `Hide`.

Users can review the filters that are currently used to hide media via `Settings` > `Privacy` > `Hidden items`.

### Why does the app show thumbnails with a broken image symbol?

When the app shows these broken thumbnails, it is either:
1) media in a format that Aves cannot decode, or
2) obsolete files that are no longer on storage but are still registered in the Android Media Store. This happens when another app does not move or delete files the proper way.

For obsolete files, you can safely delete them in Aves, but to prevent this situation from happening again you should stop using the other app that moved or deleted these files the wrong way.

## Albums

### Why isn't my album in the `Albums` page?

All folders containing images should appear in the `Albums` page. If an album is not listed, it may be because:
- the folder does not contain images or videos,
- the folder is hidden at the system level (its name starts with "."),
- the folder content is excluded from media listing at the system level (it contains a file called ".nomedia"),
- the folder content is excluded from your collection in Aves (see `Settings` > `Privacy` > `Hidden items`),
- the media files inside the folder were not properly registered by the app that created them,
- the folder is on an OTG external drive.

### What are dynamic albums?

Dynamic albums are albums composed of media items matching a custom filter set, contrary to regular albums which are composed of media items in a specific storage folder. Dynamic albums are sometimes called "Smart albums" in other apps.

### How do I create a dynamic album?

1) refine your collection with one or more filters in the `Collection` page,
2) go to the top right `...` menu and select `Add dynamic album`,
3) enter the album name and tap `Create`.

### How can I see which filters are used by a dynamic album?

1) go to the `Albums` page,
2) tap on the dynamic album,
3) in the `Collection` page, long press on the dynamic album filter,
4) select `Split` in the context menu.

## Tags

### How do I add a tag to items?

For individual items, you can do as follows:
1) open the item in the viewer,
2) go to its `Info` page,
3) tap on the button with a tag icon (or go to the top right `...` menu and select `Edit tags`),
4) in the text field enter your tag,
5) tap the top right button with a check mark to save.

To quickly add one of the most recently used tags:
1) long press on the tag button,
2) drag your finger to the tag,
3) release.

For multiple items, you can do as follows:
1) select the items (with a long press),
2) go to the top right `...` menu and select `Edit` > `Edit tags`.
3) in the text field enter your tag,
4) tap the top right button with a check mark to save.

### How do I delete a tag?

1) go to the `Tags` page,
2) select the tag (with a long press),
3) go to the top right `...` menu and select `Delete`.

### How do I rename a tag?

1) go to the `Tags` page,
2) tap on the tag (you should now see all the items with that tag on the `Collection` page),
3) select all the items,
4) go to the top right `...` menu and select `Edit` > `Edit tags` (you should now see the tag editor),
5) tap on the `X` next to the tag you want to rename,
6) type in the text field the new tag and apply it,
7) tap on the top right `Save` button (the check mark icon).

## Map

### Can I add custom map styles?

Yes, for raster tile providers:
1) go to the `Map` page,
2) tap the `Select map style` button in the top right corner,
3) tap the `Add style` button,
4) fill the `Name` and `URL` fields. The URL is a template with the typical placeholders:
- `{x}` and `{y}`: tile coordinates,
- `{z}`: zoom level,
- `{s}`: subdomains (optional, `"a, b, c"` by default)
- `{r}`: retina mode (optional)

[Here are some examples.](https://github.com/deckerst/aves/wiki/Custom-maps)

## Misc

### Can I change the size of thumbnails?

Yes. Use the pinch-to-zoom gesture on a thumbnail.

### Can I play videos with an external player?

Yes. Enable `Settings` > `Video` > `Controls` > `Buttons` > `Open with other player`.

### Should I enable hardware acceleration to play videos?

Generally, yes. Aves gives 3 options regarding hardware acceleration:
1) `disabled`: videos are decoded using software only, which is usually more demanding on CPU, and can lead to video stuttering,
2) `enabled`: a suitable codec is searched to decode the video with hardware acceleration,
3) `forced`: videos are forced to be decoded using hardware acceleration via `MediaCodec`.

Options `enabled` and `forced` are generally more performant but decoding can fail or be subpar depending on the specific codecs shipped with your device.

### Why are some items tagged with the wrong country?

When an item has GPS coordinates, they are interpreted by Aves in 2 steps:
1) the first step is fast and does not require local geocoding services, but it is approximate and yields just a country ID (e.g. "PRT").
2) the second step takes more time and requires a geocoding service on the device (typically the Google Mobile Services), but it yields a full address with the country name (e.g. "Portugal"), region, city, etc.

Without geocoding services installed on the device, Aves can only provide approximate country identification (which is often inaccurate near borders).

If you need more precise geocoding, you should either enable the Google Mobile Services, or install something like [microG](https://microg.org/). Geocoding backend itself can be provided by [Nominatim](https://nominatim.org/).

### Why is auto settings export failing?

The export JSON file is not media, so Aves can only modify it if it has ownership of that file. When Aves originally creates the file, it takes ownership of it, but it may lose ownership if the file is modified by another app, or if Aves is uninstalled and reinstalled.

To solve this:
1) delete the existing export JSON file on storage with any file manager app,
2) in Aves, disable and enable again the `auto settings export` to make sure that you give write access to the export directory so that the JSON file can be created.

### Any hidden feature?

[Yes.](https://github.com/deckerst/aves/wiki/Search-Query-Syntax)
