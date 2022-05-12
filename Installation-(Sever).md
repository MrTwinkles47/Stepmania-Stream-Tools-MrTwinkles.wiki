**Installation of SMRequests for self-hosting**
## Prerequisites
* Nginx/Apache or some kind of web hosting
* PHP 7.4.x
* MariaDB 10.3.2 or later (MySQL is currently not supported)
* phpMyAdmin or similar DB management software

## Installation
1. Clone or copy the `/request_list` directory of the most recent [release](https://github.com/MrTwinkles47/Stepmania-Stream-Tools-MrTwinkles/releases/latest) to the web host directory of your web server.
## Configuration
### PHP
1. Depending on your web hosting setup, the specific steps to configure PHP will vary.
2. Using your control panel or by editing the `php.ini` directly, confirm the PHP extensions `mbstring` and `mysqli` are enabled.
3. Also, enable PHP `file_uploads` and set the maximum size limit to >=5MB. 
### MariaDB and phpMyAdmin
1. Create a database and user credentials.
2. Import the `/sql/mysql_schema.sql` schema file to your newly created database.
### SMRequests
1. Navigate to the `/request_list` folder.
2. Rename the `config.example.php` file to `config.php`.
3. Complete the config file by adding your db information, security key, etc.
4. You should now see your (empty) songlist at `[URL]/songlist.php`.

**Configuration is complete!**