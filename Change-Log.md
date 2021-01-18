### 1.1.8
 * Added country flag for originating IP

### 1.1.7
 * max of 10 IPs displayed on dashboard pie chart
 * unknown bot version numbers are now shown as 'x'

### 1.1.6
 * UI fixes
 * unknown bot alerting now alerts a different code for unknown bot / known bot impersonation
 * code 24002 - unknown bot
 * code 24001 - whitelisted bot impersonation
 * accept header monitoring added with no alerting / blocking. 
    consider adding blocking for requests with missing headers when not in whitelist / browser required modes.
 * support for block_file configuration. All blocks can be written to a file in config.ini.  to disable, set to false.

### 1.1.5
 * added /bitfire dashboard
 * support for reporting / non-blocking mode
 * elastic search bot monitor
 * improved alert code mappings

### 1.0.5
 * performance improvements
 * code cleanup
 * config.ini structure improvements
 * feature policy default to deny
 * comment removal
 * remove headers.php from critical code path
 * default cache type from no_operation to shm
 * updatekeys.sh now also updates all system php.ini with prompt (sudo root password required)
 * fixed bug in apcu cache path

### 1.0.4
 * update configuration files
 * improve configuration parameter names