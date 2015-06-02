### jPOS-EE 2.0.9-SNAPSHOT
* Move baseline to Java 1.8 [bb6d006](https://github.com/jpos/jPOS-EE/commit/bb6d006)
* UserManager defaults to `VERSION.ONE (PBKDF2WithHmacSHA256)` hash; please note this requires an `ALTER TABLE eeuser` as the `password` column is now called `passwordHash` [d943fc9](https://github.com/jpos/jPOS-EE/commit/d943fc9)


### jPOS-EE 2.0.8 -- released 2015-02-28
