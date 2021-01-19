### 1.1.8
 * Added country flag for originating IP
 * In some cases whitelisted bots could be logged when requesting 404 pages.  This has been removed.
 * Minor performance improvements.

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