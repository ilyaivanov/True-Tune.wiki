## Overview
I would like to organize my music. So it would be nice to have an ability to create playlists and add artists, albums or tracks to them. Cool thing would be to have an ability to create custom, curated playtracks, thus we are settings a good basis for them with Playlists. 

## Acceptance criteria

* Should be able to create custom playlists and add artsits, albums, tracks there. 
* Should be able to play them from playlists. When one item is finished in playlist, next should be continued (see task details)
* Show current playlist when current album is shown (sidebar)
* Playlists search
* Adding to a specific playlist from search, artist-details, sidebar and player components

## Research

Figure out if it is feasible to store artists near to albums and tracks. Albums and tracks are fixed-sized entities, which rarely exceed 60 minutes. Maybe consider storing only albums and tracks.

UX - on adding and item into a playlist, nice real example of adding something to a playlist [at goodreads](https://www.goodreads.com/review/list/20444682?shelf=to-read).
Click edit under the shelves - dropdown with search is a nice solution. 

## Problems

Figure out how to show visually several albums and single tracks on a sidebar. 

Think about ability to load multiple albums\artists into a playlist. Maybe add the ability to "stack" multiple albums into a Player, it will show "next album" "prev album".

Another idea is to click "play playlist" and expand playlist. This will highlight album on the left side in the context, right bar will always show a single album. 
In other words, playlist can show tree-like structure with nested albums in artists. You can re-arrange them within a playlists. Maybe re-arrange tracks as well. Maybe use jsTree for a playlists.



