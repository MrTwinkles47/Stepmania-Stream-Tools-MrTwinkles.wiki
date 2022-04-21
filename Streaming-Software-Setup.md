### Request Board
To show the request board/widget on stream, add a new broswer source for `[URL]/show_requests.php?security_key=[KEY]`
   * If you are using multiple broadcasters, append `&broadcaster=[BROADCASTER]`
   * To display a custom number of requests, append `&length=[#]`
   * For "offline/admin mode", append `&admin` to the end of the URL to add buttons for manually marking songs as completed, skipped, or banned.
### Stream and request stats
To show stats on stream, add a new browser source for `[URL]/stats.php?data=[?]`
   * [?] = "songs" : ## songs played this session
   * [?] = "requests" : ## requests this session
   * [?] = "scores" : table of top scores for the session
   * [?] = "recent" : most recently played songs and their scores
   * [?] = "requestors" : list of top 5 requestors for the session
   * [?] = "requeststatus[&onlystate]" : current status of the requests (on/off)
   * [?] = "endscreenscroll" : session requests, requestors, and scores in end-credits style