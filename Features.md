# Introduction
A user should be able to do 3 actions: 
1. [import songs](#Import)
2. [search, filter, sort the songs](#Find)
3. [read the song](#Read)

[Editing a song](#Edit) should be done via the website but we can implement a really basic editor in the app if needed.

# Import
The first step to use the app is to import songs. This process must be as easy as possible. We will adapt this process over time. It will be done in 2 steps:
1. Import songs from the local storage or searching with the API (beta)
2. Import songs only through the API and sync with an account (if connected)

# Find
Now that we have songs on our app, we need to access the song we want really fast. Here are some features to help:
* Playlists or Sets
* Search
* Sort
* Filters
* Tagging

## Playlists or Sets
With playlists, we can group songs together and sort them. This is particularly useful for concerts, performances,...

## Search
This feature is essential to find a song quickly and easily at any moment. The search can be improved over time. We will start by a basic search on the title/artist. We can then extend it to the lyrics.

## Sort
The songs will be sorted by default by title (a-z). We can add options to sort (ascending/descending) by title, artist but also by import date.

# Read
Reading the songs is the most important part! We need to:
* [Style every component of a chordpro](#style)
* [Transpose](#transpose)
* [Auto-scroll](#auto-scroll--page-turner)
* [Show/hide components (tabs, comments,...)](#showhide-elements)
* [Chord diagrams](#chord-diagrams) 

## Style
We want to be able to customize the display of a song. The customization will be set on 2 levels: globally and per song.\
The global display can be modified via the settings menu.\
The per song display is set directly in the song reader. We can add a "Make default" button to update the global settings with the display settings of the current song. We can also add a "Reset" button to come back to the default display settings.\
There are 3 customizable font parameters:
* Size
* Color
* Emphasis (bold or italic)
* Family

The size will have a min and max value to avoid unexpected behaviors. We can add a master text size to increase all size (like a zoom feature).\
The user will be able to choose between a few colors. Custom colors is not really useful.\
We can offer the possibility to choose between a few font families. This is a non essential feature. This parameter will be applied globally.

## Transpose
This is an essential feature. It allows the musician to change the key of the song. Here are some important things to consider:
* Show the current key
* Allow to choose the mode. Example: Bb or A#
* Transpose by respecting the key. If it's a sharp key then every chord should be sharp.\
Example: we can transpose from **C** `C Am F G` to **Ab** `Ab Fm Db Eb` or **G#** `G# E#m C# D#`. This is how it should be. One problem: the double sharp/flat notation. ChordPro doesn't seem to allow that. If it's really not possible, we can transform the chord in the corresponding flat/sharp mode chord (ex: F## => G)
* Add a reset button and/or show the original key
* Transpose by key instead of steps. One step can be two keys (cf. the example with C, Ab and G#)

## Auto-scroll / Page-turner
Automatically scroll down the page at a specific speed. ChordPro has the duration meta-data that can be used to calculate the speed. If the duration is not specified, the user should be able to choose it (default value to 4:00). It would be also nice to have the possibility to increase/decrease the speed by a percentage. This is really interesting for training purpose.\
We can also add a delay setting to delay the scrolling to allow the musician to be ready. We can also set a default delay (3 sec).\
The page-turner is another possibility. A simple tap on the screen make it go one screen up/down. Nice if you don't like having the text moving all the time (but you need a hand). We could maybe link it to a pedal.

## Show/Hide elements
Allow the musician to hide chordpro elements that she does not want.\
This is interesting for the **tabs** and maybe for the **comments**.

## Chord diagrams
For beginners, it's always nice to be able to see the chord diagrams. We can show the chord diagram by tapping on a chord name. I wanted to make the app available to all musicians. If we choose to show the chords to the user then it would be nice to let her choose between guitar, ukulele and piano.\

## Extra's
ChordPro offer 2 meta-data's we could use: capo and tempo.\
One feature could be to select which capo we want to use and transpose accordingly. Really useful to play a song wrote for a guitar on the piano (=> capo 0). Capo 0 could be a button to directly transpose to the right key.\
We could use the tempo value to make a sound or a display change (flash, movement,...). Could be useful to know the speed of the song before starting to play (stress can make us go faster ^^)

# Edit
As mentionned before, the edit feature is not really meant to be in the App. But sometimes it's by playing the song that we detect small errors. We can implement a basic editor for these small changes.
This editor will simply be an editable text area. We can add a save button and a sync button to sync the changes with the online version (cf. API). 