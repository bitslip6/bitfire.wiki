## BitFire System Configuration 

BitFire contains many configuration items to suit a large number of users and use cases.  Here we go over each configuration item in detail.

#### Caching
 BitFire avoids network and disk access.  Instead it uses an in-memory caching system and supports several back-ends, [SHMOP](https://www.php.net/manual/en/book.shmop.php) (compiled into PHP on 99% of installs), APC and [APCu] (https://www.php.net/manual/en/book.apcu.ph).  We also support SHM from the [Semaphore] (https://www.php.net/manual/en/ref.sem.php) extension.   The SHM cache mechanism doesn't always store values as long as we like and is not recommended for production use. 

```ini
; only shmop or apcu are recommended 
cache_type = 'shmop'
```


