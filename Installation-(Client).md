**Installation of SMRequests for use with the hosted service**
## Prerequisites
* StepMania [5.0.12](https://github.com/stepmania/stepmania/releases/tag/v5.0.12), [5.1-b2](https://github.com/stepmania/stepmania/releases/tag/v5.1.0-b2), and [5.1-new](https://github.com/stepmania/stepmania/wiki/Compiling-StepMania)
* Project OutFox up to [Alpha 4.12](https://projectoutfox.com/releases/5.3.0-alpha-4.12.0). (Later versions may work too, but are untested. If you are already using a later version, no need to downgrade.)
* ITGmania [0.6.1](https://github.com/itgmania/itgmania/releases/tag/v0.6.1)(or newer)
* At least one local or USB profile set up and enabled

## Installation
1. Download the most recent [release](https://github.com/MrTwinkles47/Stepmania-Stream-Tools-MrTwinkles/releases/latest) and extract the contents anywhere on your computer.
   * Note: You will only need the `/client_scrapers` folder. All other content can be deleted.
2. Download [PHP 7.4.33 NTS x86/x64](https://windows.php.net/downloads/releases/php-7.4.33-nts-Win32-vc15-x64.zip) (Final Release Link).
3. Extract the contents of the PHP program files to a location on your computer, typically `C:/php`.
    * If you wish to use a different location than `C:/php`, you will need to modify the appropriate lines in the `/client_scrapers/*.bat` files.

## Configuration
### StepMania
1. If you have a fast hard drive or SSD, disable `FastLoad` in system options or by editing the `Preferences.ini` file.
2. Delete all cache files in your StepMania `/Cache/Songs/*` directory.
3. Start StepMania to allow it to rebuild your cache files. Once the game is fully booted, you may close it.

### PHP
1. Navigate to the folder where you copied the PHP files (`C:/php`) 
2. If no `php.ini` exists in the `C:/php` directory, rename the `php.ini-production` file to `php.ini`
3. Open `php.ini` in your favorite text editor and enable the following extensions:
    * Enable the cURL extension by removing the semicolon in front of `;extension=curl` -> `extension=curl`
    * Enable multi-byte string functions by removing semicolon in front of `;extension=mbstring` -> `extension=mbstring`

### SMRequests (client scrapers)
1. Navigate to the `SMRequests/client scrapers` folder.
2. Rename the `config.example.php` file to `config.php`.
3. Complete the config file by adding your StepMania directories, profile information, URL, security key, etc.

**Configuration is complete!**