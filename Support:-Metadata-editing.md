# Aves

| Operation                 | JPEG  | GIF  | PNG   | WEBP | TIFF  | HEIC                                                | MP4                                        |
| ------------------------- | ----- | ---- | ----- | ---- | ----- | --------------------------------------------------- | ---- |
| 📅 Edit date              | ✅ E   | ✅ X | ✅ E  | ✅ E  | ❌    | [#145](https://github.com/deckerst/aves/issues/145) | ✅ X |
| ↪️ Edit orientation       | ✅ E   | ❌   | ✅ E  | ✅ E  | ❌    | [#145](https://github.com/deckerst/aves/issues/145) | ✅ M |
| 🌐 Edit location          | ✅ E   | ❌   | ✅ E  | ✅ E  | ❌    | [#145](https://github.com/deckerst/aves/issues/145) | ✅ M |
| 📝 Edit title/description | ✅ EXI | ✅ X | ✅ EX | [#1405](https://github.com/deckerst/aves/issues/1405) | ✅ XI | [#145](https://github.com/deckerst/aves/issues/145) | ✅ X |
| ⭐ Edit rating            | ✅ X   | ✅ X | ✅ X  | [#1405](https://github.com/deckerst/aves/issues/1405) | ✅ X  | [#145](https://github.com/deckerst/aves/issues/145) | ✅ X |
| 🏷️ Edit tags              | ✅ XI  | ✅ X | ✅ X  | [#1405](https://github.com/deckerst/aves/issues/1405) | ✅ XI | [#145](https://github.com/deckerst/aves/issues/145) | ✅ X |
| Remove metadata           | ✅     | ❌   | ❌    | ❌    | ✅    | [#145](https://github.com/deckerst/aves/issues/145) | ❌   |

* E: Exif (create/modify)
* I: IPTC (modify only)
* M: MP4 (create/modify)
* X: XMP (create/modify)

# Android Libraries (Writing)

| Format  |      | Pixy | kim | ExifInterface | commons-imaging |
| ------- | ---- | ---- | --- | ------------- | --------------- |
| JPEG    | Exif | ✅   | ✅  | ✅            | ✅
|         | IPTC | ✅   | ✅  | ❌            | ❌ ("soon")
|         | XMP  | ✅   | ✅  | ✅*           | ✅
| GIF     | XMP  | ✅   | ✅  | ❌            | ✅
| PNG     | Exif | ✅   | ✅  | ✅            | ❌
|         | IPTC | ❌   | ❌  | ❌            | ❌
|         | XMP  | ✅   | ✅  | ✅*           | ✅
| WEBP    | Exif | ❌   | ✅  | ✅            | ❌
|         | XMP  | ❌   | ✅  | ✅*           | ❌
| TIFF    | Exif | ✅   | ❌  | ❌            | ?
|         | IPTC | ✅   | ❌  | ❌            | ❌
|         | XMP  | ✅   | ❌  | ❌            | ✅
| HEIC    | Exif | ❌   | ❌  | ❌            | ❌
|         | XMP  | ❌   | ❌  | ❌            | ❌
