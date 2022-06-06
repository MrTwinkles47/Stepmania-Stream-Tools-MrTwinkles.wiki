### Chat Commands 
* Songlist
    * `!songlist` : Link to a webpage of songs that can be requested
* Request Commands
    * `!request "song name"` : Request a song by song title lookup
    * `!requestid "songID"` : Request a song by its unique ID
    * `!cancel #` : Cancel your nth request (cancels last request if no number is specified)
* Random Request Commands
    * `!random`* : Picks a random song that has been played at least once
    * `!top`* : Picks a random song from the top 100 most played songs
    * `!portal` : Picks any random song
    * `!gitgud`* : Picks a random song with a below average score from the top 10% of songs played
    * `!unplayed`* : Picks a random song that has never been played
    * `!randomroll`* : Responds with 3 random songs, which then can be requested by ID
    * `!theusual` : Picks a random song from your top 5 most requested songs
* Special Request Commands
    * `!random["something"]` : Queries the song list filtering by pack name and credit. Examples:
        * `!randomddr` : Picks a random official DDR song
        * `!randomitg` : Picks a random official ITG song
        * `!randomben` : Picks a random song charted by Ben Speirs
        * `!randomhellkite` : Picks a random song charted by HellKiteChaos
        * `!randombgs` : Picks a random song charted by iamBGS
        * `!randomfearmix` : Picks a random song from the FEARMIX packs
        * `!randomcafecursed` : Picks a random song from the Cafe Cursed packs
* Moderator/Broadcaster Commands
    * `!skip [#]` : Skip the nth request (skips last request if no number is specified)
    * `!complete [#]` : Complete the nth request (completes last request if no number is specified) [For use as a fallback, if a request is not auto-completing.]
    * `!whitelist @user` : Whitelist a user to remove all request cooldowns
    * `!banuser @user` : Ban a user’s ability to request songs
    * `!bansong "song name" [#random]` : Ban a song by song name. Append `#random` to ban the song from random commands only.
    * `!bansongid "songID" [#random]` : Ban a song by song id. Append `#random` to ban the song from random commands only.
    * `!requesttoggle [custom message]` : Enable/Disable taking requests. A custom message can be appended when disabling requests
    * `!stepstype [singles/doubles/off]` : Set a steps-type limit (singles/doubles) for requests
    * `!meter [#/off]` : Set a max difficulty meter for requests

*_Requires use of the real-time Stats.xml scraping_

### Chat Command Modifiers
When using a request command, the steps-type and/or difficulty can be specified by using `#stepstype` and `#difficulty`.

Examples: 
* `!request algorithm  #singles #expert`
* `!gitgud #doubles`


