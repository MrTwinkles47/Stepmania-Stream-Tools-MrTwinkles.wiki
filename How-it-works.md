There are several pieces to the puzzle here:

### 1. Song Scraper
This scripts scans your StepMania 5 `Cache/Songs/*` directory to send song/chart metadata to the remote database.  

### 2. Song Requests Scripts
This software allows incoming calls to request songs from the Twitch chatbot. When somebody says "!request Some Song", the chatbot sends their Twitch username, requested song title, and other information to an endpoint. The script searches the database created by the song scraper for songs matching the title. If there is more than one match, it returns the top 5 matches with their titles, packs, and ID numbers. A Twitch user can use "!requestid 1234" to request a song by ID instead of by name. This is useful to pick a specific version of a song with a title shared by many songs.

Request restrictions are put in place by the use of cool-downs. For example, users are limited to a certain number of requests based on the current length of the request board. Users are also prevented from requesting songs that have been requested within the past hour. A global cool-down is applied when the board has too many open requests. A user can be whitelisted to lift all request restrictions.

#### Chat Command Examples:

---

**ddrdave**: !request Algorithm

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&song=Algorithm")

(script responds with "ddrdave requested ALGORITHM from DDR A"

**chatbot:** ddrdave requested ALGORITHM from DDR A

---

**ddrdave**: !request Trip Machine

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&song=Trip+Machine")

(script responds with "Top matches (request with !requestid \[song id\]): \[ 1090 > SP-TRIP MACHINE\~JUNGLE MIX\~ from DDR 2ndMIX \]\[ 3013 > SP-TRIP MACHINE\~JUNGLE MIX\~(SMM-Special) from PS2 - DDR X JP \]\[ 1939 > SP-TRIP MACHINE\~JUNGLE MIX\~(X-Special) from DDR X \]")

**chatbot**: Top matches (request with !requestid \[song id\]): \[ 1090 > SP-TRIP MACHINE\~JUNGLE MIX\~ from DDR 2ndMIX \]\[ 3013 > SP-TRIP MACHINE\~JUNGLE MIX\~(SMM-Special) from PS2 - DDR X JP \]\[ 1939 > SP-TRIP MACHINE\~JUNGLE MIX\~(X-Special) from DDR X \]

---

**ddrdave**: !requestid 1090

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&songid=1090")

(script responds with "ddrdave requested SP-TRIP MACHINE\~JUNGLE MIX\~ from DDR 2ndMIX")

**chatbot**: ddrdave requested SP-TRIP MACHINE~JUNGLE MIX~ from DDR 2ndMIX

---

**ddrdave**: !request Some Song That Doesn't Exist

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&song=Some+Song+That+Doesnt+Exist")

**chatbot**: Didn't find any songs matching that name! Try the !songlist

---

**ddrdave**: !requestid 1090

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&songid=1090")

**chatbot**: That song has already been requested recently!

---

**ddrdave**: !cancel

(chatbot makes a call to "https://www.mywebsite.com/twitch/request.php?user=ddrdave&cancel")

(script responds with "Canceled ddrdave's request for SP-TRIP MACHINE\~JUNGLE MIX\~")

**chatbot:** Canceled ddrdave's request for SP-TRIP MACHINE\~JUNGLE MIX\~

### 3. SongList
This is just a php web page that pulls the whole list of songs from the song scraper's DB and displays them with IDs. A search box and sort-able columns are provided for users to filter results.

#### Example:

**ddrdave**: !songlist

**chatbot**: The song list can be found here: https://www.mywebsite.com/twitch/songlist.php

### 4. Requests List Board
This is the web view of the current requests list. This is shown in OBS as a web source. It checks for new requests, completions, and cancellations every 5 seconds. It adds new song requests to the top of the list, removes canceled requests from the list, and applies a specific CSS class to completed songs (dim them and applies a green checkmark). It plays a sound effect when a song is requested, and a different sound when a song is canceled. It uses Jquery and CSS to do fancy animations for each. This page hits a specific php script that returns the new song requests (etc). More details in the readme for the request list widget.