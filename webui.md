# A hopefully complete usage guide to the web UI

- [A usage guide to the web UI](#a-hopefully-complete-usage-guide-to-the-web-ui)
  * [Desktop](#desktop)
    + [Overview](#overview)
    + [Left column](#left-column)
      - [Suggestion](#suggestion)
      - [History](#history)
    + [Middle column](#middle-column)
    + [Right column](#right-column)
      - [Dictionary management (one book)](#dictionary-management--one-book-)
      - [Group management (multiple books)](#group-management--multiple-books-)
      - [Settings (cog)](#settings--cog-)
      - [Group selection](#group-selection)
  * [Mobile](#mobile)
    + [Search](#search)
    + [Definition](#definition)

## Desktop

### Overview

![Overview](https://github.com/Crissium/SilverDict/assets/91039086/ee0a6f3e-6d06-4194-b3ec-e69444b285f1)

The web UI is divided into three columns:
- Left: search bar, suggestion, history
- Middle: retrieved definitions
- Right: settings, dictionary list

### Left column

#### Suggestion

- Navigate through the word list with the up/down arrows.
- Press enter to search for the highlighted suggestion.
- Click on any word to search for it.

#### History

- The 'clear' button clears the search history. The action cannot be undone.
- The 'export' button exports the search history to a JSON document (you can think of it as a plain .txt if the term sounds unfamiliar). It is saved at the default download directory of your browser.
- Click on any word to search for it.

### Middle column

- The buttons '+' and '-' are used to control the font size.
- Click on a word to populate the search bar with it.

### Right column

#### Dictionary management (one book)

- Click on the icon showing a pencil next to the dictionary name to change it.
- Click on the cross icon to remove the dictionary (the dictionary files are not deleted).
- Click on the '+' icon to manually add a dictionary.

#### Group management (multiple books)

- Click on the '+' icon to add a new group.
- When the selected group is not the default group:
  - Click on the cross icon to remove the group.
  - Click on the pencil icon next to the group name to change the group's name.
  - Click on the pencil icon next to the language list to change the group's languages.
- Click on the right arrow to add the highlighted dictionary in the left column to the selected group.
- Click on the left arrow to remove the highlighted dictionary in the right column from the selected group.
- Use the up/down arrows next to the names of the dictionaries in the right column to reorder the dictionaries. The relative order would be reflected across all groups.

#### Settings (cog)

- Click on the pencil icon next to the history size to change it, and click on the tick to confirm.
- Ditto with the suggestion size.
- The two text buttons do what they say.
- Type a new source directory in the input field and press enter to add it.
- Click on the cross next to a source to remove it. The directory itself would not be deleted, nor would the dictionaries within.

#### Group selection

- When there is an active search term, changing the group will trigger a new search.
- Click on a dictionary to jump to it in the middle column.

## Mobile

The mobile UI adopts a single-column layout.

### Search

![Search](https://github.com/Crissium/SilverDict/assets/91039086/0e0341b7-67a4-4fc4-8a0f-41de711bd93e)

- When the search bar is empty, the history is shown; otherwise suggestions are shown.
- Tap on a word to search for it.
- Pressing enter will search for the first suggestion.
- Tap on the icon showing multiple books to open the group selection dialogue.
  - The three settings icons do the same things as their desktop counterparts.
  - They have display issues at the moment and are almost unusable.

### Definition

![definition](https://github.com/Crissium/SilverDict/assets/91039086/bbd3985b-433f-40dd-ab37-3c077b8cb2f4)

- Tap on the search bar to go back to the search page.
- Tap on the icon showing multiple books to open the group selection dialogue.
  - Change the group to trigger a new search.
  - Tap on a dictionary to jump to it.
- Tap on a word to populate the search bar with it.
- Tap on the '+' and '-' buttons to change the font size.
- Tap on the left arrow to go to the second entry in history (could be rather counter-intuitive).