### Introduction

Web push is not supported on insecure non-HTTPS sites. As a workaround, we and other push providers simulate web push on HTTP sites by opening a popup to a subdomain of our own secure site (e.g. https://*subdomain*.onesignal.com). 

Users are then subscribing to https://*subdomain*.onesignal.com, and not subscribing to the parent HTTP site itself. This is why notifications from HTTP sites are displayed as being from *subdomain*.onesignal.com; the notification is really from the subdomain of our site and the HTTP site itself isn't part of any of this.

When users visit http://yoursite.com, our SDK still needs to know whether the user is subscribed or not. Our SDK performs cross-domain messaging with an iFrame pointing to https://*subdomain*.onesignal.com. Our iFrame is allowed to read data stored on the origin's IndexedDB database (due to the same-origin policy), and the iFrame post-messages this data back to the host page.

### Goal

1. You have multiple sites http://a.com, http://b.com, http://c.com or multiple subdomains of one site you'd like to support push notifications on.

2. Each of these sites will be able to subscribe to and unsubscribe from push notifications separately.

### Requirements

1. Your custom https://subdomain.yoursite.com must be served over HTTPS.

### Technical Implementation

1. Choose a subdomain to subscribe users on (e.g. https://push.yoursite.com). Create a blank (for now) subscription page like https://push.yoursite.com/subscribe where users will be redirected to in the HTTP subscription popup. Create another blank page (just for now) like https://push.yoursite.com/iframe to be used later for the iframe you'll place on each of your sites.

    *What you've made*: A subdomain to subscribe users on, and two blank pages to be used later on in this guide (e.g. /subscribe and /iframe).

2. Follow our [HTTPS web push setup guide](https://documentation.onesignal.com/docs/web-push-sdk-setup-https) for https://push.yoursite.com/subscribe. You should be able to subscribe yourself on https://push.yoursite.com/subscribe for now, just to know your initial integration is correct. The way users subscribe will be modified further down this guide, since users from each of your sites share the same subscription on https://push.yoursite.com/subscribe, and we have to differentiate users coming from a.com, b.com, and c.com.

    *What you've made*: A working https://push.yoursite.com/subscribe page that can subscribe visitors to push notifications. This isn't our final page yet though! A lot of modifications need to be made to this page.


3. Add this starter code to https://push.yoursite.com/iframe:

    ```html
<html>

<head>
    <script src="https://cdn.onesignal.com/sdks/OneSignalSDK.js" async="async"></script>
</head>

<body>
    <script>
        /* From: https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#Example */
        window.OneSignal = window.OneSignal || [];

        var initOptions = {};
        if (initOptions === {}) {
            console.error("Make sure to follow our HTTPS web push setup guide to change the initOptions variable here! Can't initialize OneSignal with an empty options hash.");
        }
        window.OneSignal.init(initOptions);

        // Called sometime after postMessage is called
        function receiveMessage(event) {
            // Do we trust the sender of this message?
            if (event.origin !== "a.com" ||
                event.origin !== "b.com" ||
                event.origin !== "c.com")
                return;

            // event.source is window.opener
            // event.data is {command: 'query', extra: {}}

            // Assuming you've verified the origin of the received message (which
            // you must do in any case), a convenient idiom for replying to a
            // message is to call postMessage on event.source and provide
            // event.origin as the targetOrigin.
            if (event.data.command === 'query') {
                OneSignal.push(function() {
                  Promise.all(OneSignal.isPushNotificationsEnabled(),
                              OneSignal.getTags(),
                              OneSignal.getUserId())
                         .then(function(results) {
                             event.source.postMessage({
                                    command: 'reply',
                                    extra: results
                                },
                                event.origin);
                        });
                    });
            } else if (event.data.command === 'subscribe') {
                OneSignal.push(function() {
                  var tags = {};
                  tags[event.data.extra.origin] = true;
                  /*
                  	The user is already subscribed to push notifications on https://push.yoursite.com.
                    All sites opening a popup to https://push.yoursite.com share a subscription.
                    To simulate separate subscriptions for sites, we'll just tag the subscriber as
                    having subscribed on multiple sites using our tagging system (key-value attribute pairs)
                    and when we send notifications we can target users with only a specific site's tag.
                    
                    The tag key is the site's origin. e.g. http://abc.com.
                  */
                  OneSignal.sendTags(tags);
                });
            }
        }

        window.addEventListener("message", receiveMessage, false);
		OneSignal.push(function() {
          OneSignal.on('initialize', function() {
            window.addEventListener("message", receiveMessage, false);
          });
        });
    </script>
</body>

</html>
    ```

    You'll want to eventually update this code to only accept messages from trusted origins.

    *What you've made*: An iframe that can accept queries from the host page for the user's subscription state, OneSignal ID, and stored tags.

4. For each of your sites a.com, b.com, c.com, create a hidden iFrame pointing to https://push.yoursite.com/iframe.

    ```html
<html>

<body>
    <button id="subscribe-button">Subscribe To Push Notifications</button>
    <script>
        function createHiddenDomIframe(url, name) {
            var node = document.createElement("iframe");
            node.style.display = "none";
            if (!url) {
                url = 'about:blank';
            }
            node.src = url;
            if (name) {
                node.name = name;
            }
            document.body.appendChild(node);
            return node;
        }

        function openPopup(url) {
            var dualScreenLeft = window.screenLeft != undefined ? window.screenLeft : screen.left;
            var dualScreenTop = window.screenTop != undefined ? window.screenTop : screen.top;
            var thisWidth = window.innerWidth ? window.innerWidth : document.documentElement.clientWidth ? document.documentElement.clientWidth : screen.width;
            var thisHeight = window.innerHeight ? window.innerHeight : document.documentElement.clientHeight ? document.documentElement.clientHeight : screen.height;
            var childWidth = OneSignal._windowWidth;
            var childHeight = OneSignal._windowHeight;
            var left = ((thisWidth / 2) - (childWidth / 2)) + dualScreenLeft;
            var top = ((thisHeight / 2) - (childHeight / 2)) + dualScreenTop;
            window.open(url, "yoursite-http-popup", 'scrollbars=yes, width=' + childWidth + ', height=' + childHeight + ', top=' + top + ', left= + '
                left);
        }

        var isSubscribedToOneSignal = false;
        var oneSignalUserId = null;
        var savedTags = null;

        var iframe = createHiddenDomIframe('https://push.yoursite.com/iframe');
        iframe.onload = function() {
        console.info('iFrame', iframe.src, 'finished loading.');

        // Ask our iframe whether the user is subscribed,  the saved tags 
        // OneSignal has stored for this user, and the user's OneSignal user ID, 
        // which only exists if the user is successfully subscribed
        iframe.postMessage({
            command: 'query'
        });

        function receiveMessage(event) {
            // Do we trust the sender of this message?  (might be
            // different from what we originally opened, for example).
            if (event.origin !== "https://push.yoursite.com/iframe")
                return;

            if (event.data.command === 'reply') {
                var results = event.data.extra;
                isSubscribedToOneSignal = results[0];
                savedTags = results[1];
                oneSignalUserId = results[2];

                // Dispatch the done event
                window.dispatchEvent(new Event('iframeinitialize'));
            }
        }

        window.addEventListener("message", receiveMessage, false);


        // After the iframe has sent us the user's subscription state, saved tags, and user ID
        // We can decide how to prompt the user
        window.addEventListener('iframeinitialize', function(e) {
            document.querySelector('#subscribe-button').addEventListener('click', function() {
                if (!isSubscribedToOneSignal) {
                    /*
                    	Because the user isn't subscribed to push notifications on https://push.yoursite.com,
                        we have to actually subscribe the user first before doing anything else.
                    */
                    openPopup('https://push.yoursite.com/subscribe?origin=' + location.origin);
                } else {
                  /*
                  	The user is already "actually" subscribed to push notifications. We can just set a tag on
                    their user record to say they are also subscribed to this specific site.
                    
                    We should postmessage this command to the iframe, since the iframe can easily set a tag
                    on the user, taking advantage of the methods available on the web SDK.
                  */
                    iframe.postMessage({command: 'subscribe', extra: {
                      origin: location.origin
                    }});
                }
            });
        }, false);

        });
    </script>
</body>

</html>
    ```

    *What you've made*: Some code on the host page that can open the popup for subscribing users, communicate with the iframe to "subscribe" users to different sites by using tags to virtually separate subscriptions.

5. Push notifications are subscribed to and displayed via a new browser feature called service workers. These are basically background workers that can still run code even when your site isn't running (and it's how notifications are displayed when your site isn't open). Service workers are a JavaScript file of regular JavaScript code (with special APIs). 

    Our web SDK automatically registers a service worker when users subscribe in the popup.

    Due to your special integration case, you'll have to make it such that, if a browser requests https://push.yoursite.com/OneSignalSDKWorker.js or https://push.yoursite.com/OneSignalSDKUpdaterWorker.js, return the same importScripts('...') string with a random query parameter.

    The browser will automatically check this endpoint every 24 hours and automatically update our worker if there's a change. This is important so that visitors are always using our latest web SDK! We're making major improvements in the way users receive notifications in the next few weeks, and we continue to release bug fixes for existing issues.

    For example, if I were to request https://push.yoursite.com/OneSignalSDKUpdaterWorker.js 5 times, your server might return:

    ```js
importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js?v=1');
importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js?v=2');
importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js?v=3');
importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js?v=4');
importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js?v=5');
    ```

    As long as a different query parameter is returned (random or incrementing string), the service worker should be able to update itself.

### Technical Explanation for Steps

Step #3:

The iframe sets up a message listener to accept postmessages from pages a.com, b.com, or c.com.
