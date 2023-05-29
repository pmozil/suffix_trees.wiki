# UI
## Usage
The UI created by us presents two fields:
- one to input text
- one to input search query

![ui](ui.gif)

When writing text, a popup with autocomplete suggestions will appear

Suggestions are based on the text already written.
So when you are in a process of typing a word, it will suggest words that start with the same letters.
[[the prefix tree]] is used to find the suggestions.
When you click on a suggestion, it will be added to the text.

When you click on the search button, the text will be searched for the query.
It will search for words, phrases or parts of words that match the query.
The search results will be highlighted in the text.
[[The suffix tree]] is used to find the matches.

## Technology
`PyQt6` is used to create the UI.

The main window is a subclass of `QMainWindow`.
It contains a `QTextEdit` field for text, `QLinEdit` field for search query and a `QPushButton` for search button.
To display the popup with autocomplete suggestions, a modified `QMenu`(which is typically used for context menus) is used.
