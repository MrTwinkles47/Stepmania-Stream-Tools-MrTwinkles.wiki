**How to update your installation when a new version of SMRequests is released**
### SMRequests.com user
1. Download the most recent [release](https://github.com/MrTwinkles47/Stepmania-Stream-Tools-MrTwinkles/releases/latest) and extract the contents of the `/client_scrapers` folder overwriting your existing files.
    * Note: You will only need the `/client_scrapers` folder. All other content can be deleted.
2. Open your old `config.php` file and the new `config.example.php` in your favorite text editor.
3. Copy and paste your configuration values from your `config.php` file to the new `config.example.php`.
    * Note: **NEVER** use your old `config.php` file with a new version. Config variable names may have changed or new variables may be available. See the new `config.example.php` file for information.
4. Delete your old `config.php` file.
5. Rename the `config.example.php` file to `config.php`.
6. Run `scrape songs.bat` to update your song list. 
7. In your streaming software (OBS, etc.), click "Refresh cache of current page" for all SMRequests browser source elements.

### Self-hosted
1. Do all the steps above for the client-side.
2. Download the most recent [release](https://github.com/MrTwinkles47/Stepmania-Stream-Tools-MrTwinkles/releases/latest).
3. Web Hosting
    1. Extract the contents of the `/request_list` folder to your web root directory, overwriting your existing files. 
    2. Open your old `config.php` file and the new `config.example.php` in your favorite text editor.
    3. Copy and paste your configuration values from your `config.php` file to the new `config.example.php`.
        * Note: **NEVER** use your old `config.php` file with a new version. Config variable names may have changed or new variables may be available. See the new `config.example.php` file for information.
    4. Delete your old `config.php` file.
    5. Rename the `config.example.php` file to `config.php`.
4. Database
   1. Extract the contents of the `/sql` folder to *wherever.*
   2. Import the `mysql_Alter*.sql` file(s) to your database.
        * Apply the alter files in order starting from the current version of your database to the latest release version. 