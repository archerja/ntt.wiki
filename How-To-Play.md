## How to Play

### Start game
```
$ ./ntt.py
```

##### or

```
$ python3 ntt.py
```

#### Song selection menu
##### Example Directory structure:
```
music
   Classical Music
   Disco Music
   Instrumentals
   Misc Country
   Misc Rock
   Songs of the 50s
      disc 1
      disc 2
   Songs of the 60s
      disc 1
      disc 2
   Songs of the 70s
      disc 1
      disc 2
   Songs of the 80s
      disc 1
      disc 2
```

##### Example Game Menu:
```
============================================================
           Gals              vs               Guys
            0                                  0
============================================================
Select one of the 1127 following songs: 0 played
--------------------
( a ) Classical Music (19/19 songs)
( b ) Disco Music (58/58 songs)
( c ) Instrumentals (466/466 songs)
( d ) Misc Country (113/113 songs)
( e ) Misc Rock  (160/160 songs)
( f ) Songs of the 50s (86/86 songs)
( g ) Songs of the 60s (58/58 songs)
( h ) Songs of the 70s (60/60 songs)
( i ) Songs of the 80s (97/97 songs)
----------
( r ) Random song    ( o ) Override mode    ( t ) Team menu
( ? ) help           ( q ) quit game        ( x ) Shutdown
--------------------
Pick an option:
   ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'r']
   ['o', 't', '?', 'q', 'x']
then press enter:
```

#### Selection 'a' is picked
```
then press enter: a
--------------------
Press spacebar to hear the song...
```

#### Menu after audio clip is played
```
============================================================
           Gals              vs               Guys
            0                                  0
============================================================
Select one of the following:
--------------------
( a ) answer          [artist/title revealed]
( r ) replay          [first 5 seconds]
( c ) cheat           [first 15 seconds]
( w ) whole song      [press q to stop]
( p ) play song       [artist/title revealed]
( n ) next song       [return to group selection menu]
( t ) team menu       [hide/show/rename/score]
( ? ) help
( q ) quit
--------------------
Pick ['a','r','c','w','p','n','t','?','q']
then press enter:
```

#### Selection 'a' is picked
```
============================================================

 menu: Classical Music

 title: Piano Sonata No. 8 in C minor, Op. 13

 artist: Ludwig van Beethoven

============================================================

...press enter to continue
```

#### Note:
* Enter will return to previous menu.
* Select next song "n", to start next round.
* Menu selection "a" will now show "( a ) Classical Music (18/19 songs)"

#### Optional Teams menu
```
============================================================
           Gals              vs               Guys
            0                                  0
============================================================
Select one of the following:
--------------------
( 1 ) change score for Gals
( 2 ) change score for Guys

( 3 ) change team name for Gals
( 4 ) change team name for Guys
( 5 ) show/hide teams on menus

( r ) reset scores/names/hide
( s ) save, and go back to game
--------------------
Pick ['1','2','3','4','5','r','s']
then press enter:
```
#### Note:
* Save 's', will save team name/score to configuration file.

#### Override mode
```
============================================================

 catalog: 101 One Hit Wonders

 listen to the whole song,
 or [space] to pause,
 or [left](rewind) / [right](forward),
 or [q]uit song, for answer

============================================================
```

##### Override: after "q" is pressed
```
============================================================

 catalog: 101 One Hit Wonders

 title: Baker Street

 artist: Gerry Rafferty

============================================================

 press enter for next song, or q to quit:
```

###

 help within the game

```
Help: To select a song to hear:
Help:   (a - i)    - pick a song group
Help:   (r)        - pick a random song
Help:   (o)        - override mode (continuous play)
Help:   (t)        - team menu (hide/show/rename/score)
Help:
Help: To hear the first 5 seconds of a song:
Help:   (spacebar) - when ready, press spacebar to hear the song
Help:
Help: After hearing the song:
Help:   (a) answer   - reveal the artist and title of a song
Help:   (r) replay   - hear the first 5 seconds of a song
Help:   (c) cheat    - hear the first 15 seconds of a song
Help:   (w) whole    - hear the whole song (artist/title are hidden)
Help:   (p) play     - hear the whole song (reveals song info)
Help:   (n) next     - go to next song group selection
Help:
Help:   (q) quit     - quit game
Help:   (x) exit     - turn off the computer

Press enter to exit help
```