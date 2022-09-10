# Client Scrapers Descriptions
These scrapers parse all local StepMania data required to run SMRequests. A pre-configured PHP cli environment is required. For Windows systems, convenient .bat files are provided.

### Scrape Songs Cache

This script parses the song cache files to add/update songs to the sm_songs and sm_notedata database tables.

### Upload Banners

This script finds the first image file in each pack folder, formats the name to match the name of the pack, and uploads it to the server.

### Scrape Stats

The stats scraper is responsible for automatically grabbing all your high scores and recently played songs from your Stats.xml file(s) (usually at the song evaluation screen). The data is used to automatically complete open song requests and provide information for random commands (top, gitgud, etc.). Configure the active local profile(s) or USB profile(s) in your config.php file.

# Operation Mode
SMRequests can operate in two modes:
  1. Normal Mode -- Real-time access to the SM5 machine/cabinet for automated request completions and continuous Stats.XML scraping.
      * This is the default operation mode. No additional configuration required.
  2. Offline Mode -- No real-time access to the SM5 machine/cabinet. Requests need to be manually completed and Stats.XML scraping isn't possible or cannot be continuous.
      * `$offlineMode` in `client_scrapers/config.php` must be set to `TRUE`.
      * SM5's cache folder containing all the song cache files must be copied to the machine running the php scripts. Update your config.php file to point to this "cloned" cache directory.
      * Limitations: Requests are completed manually, banner uploading is not supported, and score-based random functions will not function fully (you can scrape your existing Stats.XML file(s) occasionally to update your songs played records).

# Usage (first-run)
1. Start StepMania and allow it to build its song cache files
1. Run `scrape songs.bat`
    * A note on deleting songs or song packs/groups: StepMania does not automatically remove the associated cache files after a song is deleted.  Disabling 'Fast Load' in StepMania's settings is recommended.
1. Run `upload banners.bat` to upload your pack/group banners to the server to later be used as song background images on the request board.
1. Run `scrape stats.bat` to upload your profile's high scores and songs played records to the DB. Once the script says "Done.", you may close it.

# Usage (while streaming)
* When you stream StepMania:
    * Run `scrape stats.bat`. This script is responsible for automagically completing/marking-off requests on the request board.
* When you add or remove songs/packs from StepMania:
    * Run `scrape songs.bat` again to update the song list
    * Run `upload banners.bat` to upload new pack/group banners