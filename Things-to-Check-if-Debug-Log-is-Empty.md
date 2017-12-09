Chances are you have tried to send a debug log only to find out that nothing more than your device information is available and no actual log information beyond that. 
***
**It might look something like this:**

![submit debug log](http://res.myguardian.net/wiki/catlog/0_debug-log.png)

Chances are the log buffer size is too small on your device or even turned off.

### Let's cover the steps to check and make changes as necessary to see if we can resolve this.

1. Click on `Settings` (found under your app drawer/launcher)

![settings](http://res.myguardian.net/wiki/catlog/00_settings.png)

2. Scroll down to the bottom and look for `Developer Options`

![developer options](http://res.myguardian.net/wiki/catlog/01_developers-options.png)

**IF YOU DON'T SEE THIS, THEN THIS GUIDE WILL NOT HELP YOU**

**_If you see this, then you can continue with this to find out how to potentially resolve it._**

3. Click this option and then look for `Logger buffer sizes`

![logger buffer sizes](http://res.myguardian.net/wiki/catlog/02_logger-buffer-sizes.png)

**_If this is set to `Off` or anything less than `1M` then that's the problem._**

4. Click on this option and you will be provided a list of logger sizes

![logger sizes list](http://res.myguardian.net/wiki/catlog/03_buffer-sizes-list.png)

**_I recommend you select `16M` as it will be enough to contain sufficient activity and it is not so large that it will take up much space on your device._**

***
### Now return to the `Submit debug log` screen and you should be able to see your logs generated and continue to submit them along with your issues.