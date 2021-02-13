### 1.2.7
![release](https://img.shields.io/badge/status-ok-green)
![release](https://img.shields.io/badge/release-1.2.6-green)
![date](https://img.shields.io/date/1613064422)
 * add support for toggling configuration
 * performance improvements for corner cases


### 1.2.6 
![release](https://img.shields.io/badge/status-ok-green)
![release](https://img.shields.io/badge/release-1.2.6-green)
![date](https://img.shields.io/date/1613064422)
 * refactor some array types into objects to decrease memory usage
 * minor fixes for several corner cases
 * allow whitelisting endpoint url's for remote access

 

### 1.2.5
![release](https://img.shields.io/badge/status-out+of+date-orange)
![release](https://img.shields.io/badge/release-1.2.5-green)
![date](https://img.shields.io/date/1612398422)
 * regex review for ReDOS, resolved 1 polynominal time regex.  All regex cleared of ReDOS
 * improved PHP serialized object detection
 * improved detection of html src="injection" type cross site scripting detection


### 1.2.4
![release](https://img.shields.io/badge/status-out+of+date-orange)
![release](https://img.shields.io/badge/release-1.2.4-green)
![date](https://img.shields.io/date/1612225622)
 * reduce file and function length of several files for code climate
 * reduce nesting of several functions for code climate
 * change verified bot icon from blue check to blue shield check
 * openssl_psuedo_random_bytes has been replaces with random_bytes
 * whitelisted bots with http response code >= 300 now logged in alerts as code 31002
 * prior to 1.2.4 some ipv6 whitelist networks were not checked correctly and 
  could return not whitelisted for some whitelisted ips
 * permissions for shared memory segments and semaphores not have group write permission.  Allowing shared access
  with command line php for www-data group members.


### 1.2.3
![release](https://img.shields.io/badge/status-out+of+date-orange)
![release](https://img.shields.io/badge/release-1.2.3-green)
![date](https://img.shields.io/date/1611793622)
 * reduce file and function length of several files 
 * fix IP reporting on chart for IPv6 address ::1
 * check_domain block code chart mapping normalization
 * add request detail to dashboard
 * remove PHP warning on dashboard when report file is empty

### 1.2.2
 * version bump for release

### 1.1.9
 * minor fixes for some installs

### 1.1.8
 * Added country flag for originating IP
 * In some cases whitelisted bots could be logged when requesting 404 pages.  This has been removed.
 * Minor performance improvements.
 * Add support for "*" for bot whitelist source networks (* = from anywhere)
 * updatekeys.sh now makes config.ini.php (config cache) and bitfire/cache web writable (owned by www-data)
 * fix a bug when logging that did not save request schema
 * when reporting on blocks BitFire now continues processing even after hitting a match in "report" mode
 * add support for pulling source IP from any HTTP header
 * add support for "Forwarded" header RFC 7239 (https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)
 * add http response code to logs
 * fix total block number on by IP of dashboard
 * require_full_browser now supports "report" mode, which will update counters but not block any requests

### 1.1.7
 * Kax of 10 IPs displayed on dashboard pie chart
 * Unknown bot version numbers are now shown as 'x'

### 1.1.6
 * UI fixes.
 * Unknown bot alerting now alerts a different code for unknown bot / known bot impersonation.
 * Added code 24002 - unknown bot.
 * Added code 24001 - whitelisted bot impersonation.
 * Accept header monitoring added with no alerting / blocking. 
    Consider adding blocking for requests with missing headers when not in whitelist / browser required modes.
 * Support for block_file configuration. All blocks can be written to a file in config.ini.  to disable, set to false.

### 1.1.5
 * Added /bitfire dashboard
 * Support for reporting / non-blocking mode
 * Elastic search bot monitor
 * Improved alert code mappings

### 1.0.5
 * Performance improvements
 * Code cleanup
 * config.ini structure improvements
 * Feature policy default to deny
 * Comment removal
 * Remove headers.php from critical code path
 * Default cache type from no_operation to shm
 * updatekeys.sh now also updates all system php.ini with prompt (sudo root password required)
 * Fixed bug in apcu cache path

### 1.0.4
 * Update configuration files
 * Improve configuration parameter names