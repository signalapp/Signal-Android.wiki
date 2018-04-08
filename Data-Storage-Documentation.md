Note: This page was started by somebody who is not a developer, so do not consider this authoritative at all. Add info as you learn it.

# Android
Signal stores messages in the app's data folder located at /data/data/org.thoughtcrime.securesms/databases/signal.db

In Signal 4.15.4 and below, signal messages are optionally encrypted with a passphrase.

As of Signal 4.16, messages are encrypted with SQLCipher which stores the key in Android's KeyStore. Accessing this key in Android 6.0 and above requires a modified version of signal and root access to skip the bad signature on the modified version. In Android 5.0 and below, this key can simply be extracted from Signal's preferences file. 

# Recovery Tips
If you have an adb backup which includes /data, you should be able to just pull the signal database out of the backup.

If you have a corrupted adb backup or otherwise can't access it normally, photorec (part of the [TestDisk](https://www.cgsecurity.org/wiki/TestDisk) suite of tools) may be able to recover it. You will need to tell it to search for SQLite files. You can then grep through the results for this phrase which will be in any Signal database `CREATE TABLE identities (_id INTEGER PRIMARY KEY`

