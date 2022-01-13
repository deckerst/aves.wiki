Thanks for your interest in translating the app!

# What to Translate

The reference files are in English. Words and sentences used in the app are in these files:
- [app_en.arb](https://raw.githubusercontent.com/deckerst/aves/develop/lib/l10n/app_en.arb),
- [strings.xml](https://raw.githubusercontent.com/deckerst/aves/develop/android/app/src/main/res/values/strings.xml).

Additionally, the app descriptions (used on the Play Store and F-Droid) could be translated, but this is not essential:
- [short_description.txt](https://raw.githubusercontent.com/deckerst/aves/develop/fastlane/metadata/android/en-US/short_description.txt),
- [full_description.txt](https://raw.githubusercontent.com/deckerst/aves/develop/fastlane/metadata/android/en-US/full_description.txt).

The `Terms of Services` are only available in English, for now. Given that 1) it is mostly a legal/policy obligation, 2) most users ignore it, and 3) only the original English version is the reference for legal value, I don't think it's necessary to translate it.

# Structure of `app_en.arb`

## General
Most lines are like this:
```
"entryActionRotateCW": "Rotate clockwise",
```
In that example, `Rotate clockwise` should be translated, and `"entryActionRotateCW"` is the
key. The key gives some hint where and how it's used in the app (e.g.
`"...Tooltip"`, `"...DialogTitle"`).

## Plural

Some lines are like this:
```
  "itemCount": "{count, plural, =1{1 item} other{{count} items}}",
  "@itemCount": {
    "placeholders": {
      "count": {}
    }
  },
```
In that example, variations of the sentence are provided to handle singular and plural variations. This example provides 2 variations:
- `=1` when there is only one item,
- `other` when there are 0 or more than 1 item.

`1 item` and `{count} items` are the language-dependent parts that should be translated, the rest is code syntax and should stay as it is. The block of lines starting with `@` is required in the English reference file, but it should be removed from the translated file.

Some languages do not need plural variations, some languages have more variations than English. Even if there are no variations, the case `other` should always be there. Other cases you can use are `=0`, `=2`, `=few`, `=many`.

For reference and details, see [Formatting Messages with ICU](https://unicode-org.github.io/icu/userguide/format_parse/messages/) and [Unicode Plural Rules](https://cldr.unicode.org/index/cldr-spec/plural-rules).

# Terminology

Some terms have a specific technical meaning or they already have an established usage and cannot be freely translated.

### Animation v. Motion Photo v. Video

A `video` is an item that can contain both video and audio streams.

A `motion photo` is a combination of an image and a short video (with or without audio).

An `animation` (or `animated` item) is a sequence of images without sound. The most famous format for animations is GIF, but not all animations are GIFs, and not all GIFs are animated.

### App Inventory

The list of the apps installed on the user's device is called the `app inventory`. The expression is used by Google in their [Developer Programme Policies](https://support.google.com/googleplay/android-developer/answer/9888170).

### Aves

`Aves` is the name of the app. This should not be replaced by `Gallery` or the like. Transliteration in a different script is fine (e.g. `아베스` in Hangul for Korean), translation is not.

### Owner

For some items, the Info page will show their `owner` as the name of an app or package. The `owner` package is the one that has created or registered the item in the Android Media Store. The concept of media ownership is for permission purposes (similar to the concept of file owner on Unix
systems) and is unrelated to the way the item was created (downloaded, generated, transferred, whatever).

### Raw

`Raw` is a [format](https://en.wikipedia.org/wiki/Raw_image_format), and should be kept as `Raw`.

### Time to Take Action

`Time to take action` is an accessibility setting to give more time to people with mobility disability to react to a time limited event. The expression `Time to take action` comes from the standard Android accessibility settings.

# Typography

I'm no expert but I care about typography and try to follow recommended practices. This mostly impacts the following:
- capitalization: use title case for titles, etc.
- spacing: space around punctuation and symbols vary by language. If you need an unbreakable space you can write `\u00A0`, e.g. `Pressez «\u00A0retour\u00A0»`.
- quotation marks: [avoid straight quotes](https://practicaltypography.com/straight-and-curly-quotes.html), and use instead what would be used when publishing books in your language. No books around? [Wikipedia can help](https://en.wikipedia.org/wiki/Quotation_mark#Summary_table).

# How to Submit Your Translation

When you've completely translated the files listed in [What to Translate](#what-to-translate), and you double-checked the [Terminology](#terminology) and the [Typography](#typography) of your translation, you can open a PR or send the translated files by [email](mailto:gallery.aves@gmail.com).
