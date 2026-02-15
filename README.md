# ios-flashcards
Spaced-repetition flashcard system for iOS using Scriptable

Will need some rewriting in the future (typing code on your phone keyboard isn't very fun) but it's working.

## Features
* Spaced repetition system for learning with flashcards
* Cards can either be saved to iCloud or to Local-Storage
* optional Widget for displaying how many cards there are left for the day

### Widget
To use the widget you will have to download the [Widget-file](https://github.com/floopus44/ios-flashcards/blob/main/Vocab-Trainer%20(widget).scriptable)
After downloading you may have to run the script once. Afterwards you can add the widget by pressing 'add widget' on your home screen and searching for Scriptable. Then you will need to select one of the grey boxes, press it and select 'Vocab-Trainer (widget)' as your script. For 'When Interacting', insert the value 'scriptable:///run/Vocab-Trainer?fromWidget=true'.
