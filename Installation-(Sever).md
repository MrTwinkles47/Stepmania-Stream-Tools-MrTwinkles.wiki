# Installation of SMRequests for self-hosting
## Prerequisites
* PHP 7.4.x
* MariaDB (latest)
* Nginx/Apache/some kind of web hosting
* phpMyAdmin or similar DB management software

## Installation
### Coming SoonTM
## Configuration
### PHP
1. Navigate to the folder where you copied the PHP files (`C:/php`) 
2. If no `php.ini` exists in the `C:/php` directory, rename the `php.ini-production` file to `php.ini`
    * Enable multi-byte string functions by removing semicolon in front of `;extension=mbstring` -> `extension=mbstring`

### SMRequests (request_list)
1. Navigate to the `SMRequests/request_list` folder.
2. Rename the `config.example.php` file to `config.php`.
3. Complete the config file by adding your db information, security key, etc.

**Configuration is complete!**