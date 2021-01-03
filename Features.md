# Introduction
An user should be able to do 3 actions: 
1. [import songs](#Import)
2. [search, filter, sort the songs](#Find)
3. [read the song](#Read)

[Editing a song](#Edit) should be done via the website but we can implement a really basic editor in the app if needed.

# Import
The first step to use the app is to import songs. This process must be as easy as possible. We will adapt this process over time. It will be done in 2 steps:
1. Import songs from the local storage or searching with the API (beta)
2. Import songs only through the API and sync with an account (if connected)

# Find
Now that we have songs on our app, we need to access the song we want really fast. Here is some features to help:
* Playlists or Sets
* Search
* Sort
* Filters
* Tagging

## Playlists or Sets
With playlists, we can group songs together and order them. This is particularly useful for concert, performance,...

## Search
This feature is essential to find a song fast an easily at any moment. The search can be improved over time. We will start by a basic search on the title/artist. We can then extend it to the lyrics.

## Sort
The songs will be sorted by default by title (a-z). We can add options to sort (ascending/descending) by title, artist but also by import date.

# Read
Reading the songs is the most important part! We need to:
* Style every component of a chordpro
* Transpose
* Auto-scroll
* Show/hide components (tabs, comments,...)

## Style
We want to be able to customize the display of a song. The customization will be set on 2 levels: globally and per song./
The global display is modify via the settings menu./
The per song display is set directly in the song reader. We can add a "Make default" button to update the global settings with the display settings of the current song. We can also add a "Reset" button to come back to the default display settings.\
There are 3 customizable font parameters:
* Size
* Color
* Emphasis (bold or italic)
* Family

The size will have a min and max value to avoid unexpected behaviors. We can add a master text size to increase all size (like a zoom feature)./
The user will be able to choose in a set of colors. Custom colors is not really useful./
We can offer to choose between a few font families. This is a non essential feature. This parameter will be applied globally.

## Transpose


# Edit
