# When do we get an unsubscription event from Google?

## Clearing all browser data after subscribing, and sending another message

1. Subscribe.
2. Close the tab you subscribed on.
3. Clear all browser data (Settings -> Privacy -> Clear Browsing Data...). Select all options.

#### Do we get a unsubscription event right after the first message delivery?

No. It looks like the browser sends an unregistration message though:

![](http://i.imgur.com/IF61tdJ.png)

#### Do we get an unsubscription event right after the *second* message delivery?

Yes. Google immediately tells us the user is no longer subscribed. The browser's chrome://gcm-internals does not record any message received.