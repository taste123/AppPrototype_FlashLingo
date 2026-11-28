# FlashLingo

FlashLingo is a flashcard app for children learning BISINDO (Bahasa Isyarat Indonesia, Indonesian Sign Language). Each card shows a picture with the word in English and Indonesian. Flip it to see a looping clip of the sign.

The app is built with Flutter and runs fully offline. It has no accounts, no ads and no network calls. Progress is saved only on the device.

## What's inside

65 words in 10 levels:

| Level | Topic |
|---|---|
| 1 | Greetings |
| 2 | Colours |
| 3 | Numbers |
| 4 | The body and the face |
| 5 | School |
| 6 | Clothes |
| 7 | The home |
| 8 | Animals |
| 9 | Family & friends |
| 10 | Time |

Each level has two parts:

1. **Flashcards.** Look at the picture, read the word, and flip the card to watch the sign.
2. **Quiz.** One of three minigames:
   - **Drag:** drag each word onto its picture
   - **Scramble:** see a picture and put the letters of its English word in order
   - **Pick:** read a word and tap the right picture out of four

The quiz is scored out of 9. A score of 7 or more passes the level, earns up to 3 stars and unlocks the next level.

## Running it

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart 3.12 or newer.

```bash
git clone https://github.com/taste123/AppPrototype_FlashLingo.git
cd AppPrototype_FlashLingo
flutter pub get
flutter run
```

Run the tests with:

```bash
flutter test
```

The app runs in portrait only. iOS builds need iOS 15.0 or later.

## Project layout

```
lib/
  main.dart                 app entry, portrait lock
  data/
    content.dart            levels and vocabulary (all words live here)
    models.dart             Category and VocabItem
    progress_manager.dart   scores, stars and unlocks (shared_preferences)
  ui/
    home_screen.dart        level list
    flashcard_screen.dart   flip cards
    quiz_screen.dart        the three minigames
    widgets/                buttons, shake feedback, background
assets/
  flashcardlevelN/img/      picture for each word
  flashcardlevelN/bisindo/  sign clip for each word
```

## Adding a word

1. Put the picture in `assets/flashcardlevelN/img/` and the sign clip in `assets/flashcardlevelN/bisindo/`.
2. Add a `VocabItem` to that level's list in `lib/data/content.dart`:

```dart
VocabItem(
  en: 'Hello',
  id: 'Halo',
  img: 'assets/flashcardlevel1/img/hello.png',
  backImg: 'assets/flashcardlevel1/bisindo/halo.gif',
),
```

The asset folders are already listed in `pubspec.yaml`, so you don't need to edit it. Stop the app and run `flutter run` again to bundle the new files.

## Contributing

Issues and pull requests are welcome. Corrections to signs are especially useful. If a clip shows a sign wrong, or shows a regional variant, open an issue naming the word and the level.

## License

Code and assets are [MIT](LICENSE) licensed.

Sign clips are generated from demonstrations by a BISINDO signer and checked by that signer.
