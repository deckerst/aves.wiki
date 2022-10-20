Thanks for your interest in translating the app!

Translations are now powered by [Weblate](https://hosted.weblate.org/engage/aves/), but for the nitty-gritty of file structure, pluralization, terminology, etc. see below.

# What to Translate

The reference files are in English. Words and sentences used in the app are in these files, which __must__ be translated:
- [app_en.arb](https://raw.githubusercontent.com/deckerst/aves/develop/lib/l10n/app_en.arb),
- [strings.xml](https://raw.githubusercontent.com/deckerst/aves/develop/android/app/src/main/res/values/strings.xml).

Additionally, the app descriptions (used on the Play Store and F-Droid) __could__ be translated, but this is not essential:
- [short_description.txt](https://raw.githubusercontent.com/deckerst/aves/develop/fastlane/metadata/android/en-US/short_description.txt),
- [full_description.txt](https://raw.githubusercontent.com/deckerst/aves/develop/fastlane/metadata/android/en-US/full_description.txt).

The `Terms of Services` are only available in English, for now. Given that 1) it is mostly a legal/policy obligation, 2) most users ignore it, and 3) only the original English version is the reference for legal value, I don't think it's necessary to translate it.

# Structure of `app_en.arb`

## General

Most lines are like this:
```json
"entryActionRotateCW": "Rotate clockwise",
```
In that example, `Rotate clockwise` __must__ be translated, and `"entryActionRotateCW"` is the key. The key gives some hint where and how it's used in the app (e.g. `"...Tooltip"`, `"...DialogTitle"`).

## Plural

Some lines are like this:
```json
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

`1 item` and `{count} items` are the language-dependent parts that __must__ be translated, the rest is code syntax and __should not__ be translated.

Some languages do not need plural variations, some languages have more variations than English. Even if there are no variations, the case `other` __must__ be there. Other cases you can use are `=0`, `=2`, `=few`, `=many`.

For reference and details, see [Formatting Messages with ICU](https://unicode-org.github.io/icu/userguide/format_parse/messages/) and [Unicode Plural Rules](https://cldr.unicode.org/index/cldr-spec/plural-rules).

## Comments

Some lines are like this:
```json
  "@otherDirectoryDescription": {
    "placeholders": {
      "name": {
        "type": "String",
        "example": "Pictures",
        "description": "the name of a specific directory"
      }
    }
  },
```

Blocks of lines starting with `@` __should not__ be translated. They are only in the English reference file, and they are removed from the translated files.

This kind of block defines placeholders used in the translation of the associated key. It also sometimes provides additional context or usage examples, to help with the translation.

# Structure of `strings.xml`

Lines to translate are like this:
```xml
    <string name="analysis_channel_name">Media scan</string>
```
In that example, `Media scan` __must__ be translated, and `"analysis_channel_name"` is the key. The key gives some hint where and how it's used in the app.

# Terminology

Some terms have a specific technical meaning or they already have an established usage and cannot be freely translated.

### Animation v. Motion Photo v. Video

A `video` is an item that can contain both video and audio streams.

A `motion photo` is a combination of an image and a short video (with or without audio).

An `animation` (or `animated` item) is a sequence of images without sound. The most famous format for animations is GIF, but not all animations are GIFs, and not all GIFs are animated.

### App Inventory

The list of the apps installed on the user's device is called the `app inventory`. The expression is used by Google in their [Developer Programme Policies](https://support.google.com/googleplay/android-developer/answer/9888170).

### Aves

`Aves` is the name of the app. This __should not__ be replaced by `Gallery` or the like. Transliteration in a different script is fine (e.g. `아베스` in Hangul for Korean), translation is not.

### Owner

For some items, the Info page will show their `owner` as the name of an app or package. The `owner` package is the one that has created or registered the item in the Android Media Store. The concept of media ownership is for permission purposes (similar to the concept of file owner on Unix
systems) and is unrelated to the way the item was created (downloaded, generated, transferred, whatever).

### Raw

`Raw` is a [format](https://en.wikipedia.org/wiki/Raw_image_format), and __must__ be kept as `Raw`.

### Time to Take Action

`Time to take action` is an accessibility setting to give more time to people with mobility disability to react to a time limited event. The expression `Time to take action` comes from the standard Android accessibility settings.

# Typography

I'm no expert but I care about typography and try to follow recommended practices. This mostly impacts the following:
- capitalization: use title case for titles, etc.
- spacing: space around punctuation and symbols vary by language. If you need an unbreakable space you can write `\u00A0`, e.g. `Pressez «\u00A0retour\u00A0»`.
- quotation marks: [avoid straight quotes](https://practicaltypography.com/straight-and-curly-quotes.html), and use instead what would be used when publishing books in your language. No books around? [Wikipedia can help](https://en.wikipedia.org/wiki/Quotation_mark#Summary_table).

# How to Submit Your Translation

Translations are now powered by [Weblate](https://hosted.weblate.org/engage/aves/), but if for some reason you cannot use that platform, you can submit your translation as follows.

When you've completely translated the files listed in [What to Translate](#what-to-translate), and you double-checked the [Terminology](#terminology) and the [Typography](#typography) of your translation, you can open a PR or send the translated files by [email](mailto:gallery.aves@gmail.com).
