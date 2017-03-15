**Note:** This hasn't been updated in a while. Formatting is a little off.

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

Note: The code below is working, but will require some changes first. Make sure you substitute in the places where you see an appId with your own appId. Also make sure step #2 has been completed before moving on to step #3 so that a manifest.json exists.

1. Choose a subdomain to subscribe users on (e.g. https://push.yoursite.com). Create a blank (for now) subscription page like https://push.yoursite.com/subscribe where users will be redirected to in the HTTP subscription popup. Create another blank page (just for now) like https://push.yoursite.com/iframe to be used later for the iframe you'll place on each of your sites.

    *What you've made*: A subdomain to subscribe users on, and two blank pages to be used later on in this guide (e.g. /subscribe and /iframe).

2. Follow our [HTTPS web push setup guide](https://documentation.onesignal.com/docs/web-push-sdk-setup-https) for https://push.yoursite.com/subscribe. You should be able to subscribe yourself on https://push.yoursite.com/subscribe for now, just to know your initial integration is correct. The way users subscribe will be modified further down this guide, since users from each of your sites share the same subscription on https://push.yoursite.com/subscribe, and we have to differentiate users coming from a.com, b.com, and c.com.

   Note that for new apps you're creating, do not obtain your own web push keys from Google. Use our shared keys.

    *What you've made*: A working https://push.yoursite.com/subscribe page that can subscribe visitors to push notifications. This isn't our final page yet though! A lot of modifications need to be made to this page.


3. Add this starter code to https://push.yoursite.com/iframe:

    ```html
<html>

<head>
    <script src="https://cdn.onesignal.com/sdks/OneSignalSDK.js" async="async"></script>
    <!--<script src="https://127.0.0.1:3001/sdks/OneSignalSDK.js" async></script>-->
</head>

<body>
<script>
    function log() {
        var args = Array.prototype.slice.call(arguments);
        args.unshift(location.href + ':');
        console.log.apply(console, args);
    }

    log('iFrame page loaded and script running.');

    /* From: https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#Example */
    window.OneSignal = window.OneSignal || [];

    var initOptions = {
        appId: '4cfd343b-63ee-4322-abb3-defded9e57ed',
        autoRegister: false
    };
    if (initOptions.appId === '200c4456-0ef9-4624-87c5-4267f0f928f3') {
        log("This is just a demo! Make sure to follow our HTTPS web push setup guide to change the initOptions hash!");
    }

    OneSignal.push(function() {
        OneSignal.init(initOptions);
    });

    // Called sometime after postMessage is called
    function receiveMessage(event) {
        log('Received a postMessage message:', event);
        // Do we trust the sender of this message?

        // TODO: Be sure to implement this in the future!
//        if (event.origin !== "a.com" ||
//                event.origin !== "b.com" ||
//                event.origin !== "c.com")
//            return;

        // event.source is window.opener
        // event.data is {command: 'query', extra: {}}

        // Assuming you've verified the origin of the received message (which
        // you must do in any case), a convenient idiom for replying to a
        // message is to call postMessage on event.source and provide
        // event.origin as the targetOrigin.
        if (event.data.command === 'query') {
            OneSignal.push(function () {
                Promise.all([
                    OneSignal.isPushNotificationsEnabled(),
                    OneSignal.getTags(),
                    OneSignal.getUserId()
                ]).then(function (results) {
                    log('Got subscription state, tags, and user ID from iFrame:', results);
                    event.source.postMessage({
                                command: 'reply',
                                extra: results
                            },
                            event.origin);
                })
                .catch(function (e) {
                    log('Error in retrieving iframe state:', e);
                });
            });
        } else if (event.data.command === 'subscribe') {
            log("Setting a tag on this user record to mark that he's subscribing on:" , event.data.extra.origin);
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

4. For each of your sites a.com, b.com, c.com, create a hidden iFrame pointing to /iframe:

    ```html
<html>

<body>
<button id="subscribe-button">Subscribe To Push Notifications</button>
<script>
    function log() {
        var args = Array.prototype.slice.call(arguments);
        args.unshift(location.href + ':');
        console.log.apply(console, args);
    }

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
        window.open(url, "yoursite-http-popup", 'scrollbars=yes, width=' + childWidth + ', height=' + childHeight + ', top=' + top + ', left=' + left);
    }

    function loadIframeAndSubscriptionStates() {
        var isSubscribedToOneSignal = false;
        var oneSignalUserId = null;
        var savedTags = null;

        var iframeUrl = 'https://montana:3001/iframe.html';
        var popupUrl = 'https://montana:3001/subscribe.html?origin=' + location.origin;
        var iframeOrigin = new URL(iframeUrl).origin;
        var iframe = createHiddenDomIframe(iframeUrl);
        iframe.onload = function () {
            log('iFrame @ ' + iframe.src + ' finished loading.');

            // Ask our iframe whether the user is subscribed,  the saved tags
            // OneSignal has stored for this user, and the user's OneSignal user ID,
            // which only exists if the user is successfully subscribed
            iframe.contentWindow.postMessage({
                command: 'query'
            }, iframeOrigin);

            function receiveMessage(event) {
                // Do we trust the sender of this message?  (might be
                // different from what we originally opened, for example).

                // TODO: Eventually implement this!
//                if (event.origin !== "https://push.yoursite.com/iframe")
//                    return;

                if (event.data.command === 'reply') {
                    var results = event.data.extra;
                    isSubscribedToOneSignal = results[0];
                    savedTags = results[1];
                    oneSignalUserId = results[2];

                    // Dispatch the done event
                    window.dispatchEvent(new Event('iframeinitialize'));
                } else if (event.data.command === 'doneSubscribing') {
                    log('Got message from popup that user has finished subscribing. Registered user ID:', event.data.extra.userId);
                }
            }

            window.addEventListener("message", receiveMessage, false);


            // After the iframe has sent us the user's subscription state, saved tags, and user ID
            // We can decide how to prompt the user
            window.addEventListener('iframeinitialize', function (e) {
                document.querySelector('#subscribe-button').addEventListener('click', function () {
                    log('Clicked subscribe button.')
                    if (!isSubscribedToOneSignal) {
                        log("Because the user isn't subscribed to notifications, we're going to open a popup window" +
                            " to subscribe the user.");
                        /*
                         Because the user isn't subscribed to push notifications on https://push.yoursite.com,
                         we have to actually subscribe the user first before doing anything else.
                         */
                        openPopup(popupUrl);
                    } else {
                        log("Because the user is already subscribed to notifications, we're going to virtually " +
                            "subscribe him to this site by setting a tag on his user data.");
                        /*
                         The user is already "actually" subscribed to push notifications. We can just set a tag on
                         their user record to say they are also subscribed to this specific site.

                         We should postmessage this command to the iframe, since the iframe can easily set a tag
                         on the user, taking advantage of the methods available on the web SDK.
                         */
                        iframe.contentWindow.postMessage(
                                {
                                    command: 'subscribe',
                                    extra: {
                                        origin: location.origin
                                    }
                                },
                                iframeOrigin);
                    }
                });
            }, false);

        };
    }

    log('Host page loaded and script running.');
    loadIframeAndSubscriptionStates();
</script>
</body>

</html>
    ```

    *What you've made*: Some code on the host page that can open the popup for subscribing users, communicate with the iframe to "subscribe" users to different sites by using tags to virtually separate subscriptions.

5. Add this starter code for https://push.yoursite.com/subscribe:

    ```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <link rel="manifest" href="/manifest.json">
    <script src="https://cdn.onesignal.com/sdks/OneSignalSDK.js" async="async"></script>
    <!--<script src="https://127.0.0.1:3001/sdks/OneSignalSDK.js" async></script>-->
    <title>Title</title>
</head>
<body>
<script>
    function log() {
        var args = Array.prototype.slice.call(arguments);
        args.unshift(location.href + ':');
        console.log.apply(console, args);
    }

    function getUrlQueryParam(name) {
        var url = window.location.href;
        name = name.replace(/[\[\]]/g, "\\$&");
        var regex = new RegExp("[?&]" + name + "(=([^&#]*)|&|#|$)"),
                results = regex.exec(url);
        if (!results) return null;
        if (!results[2]) return '';
        return decodeURIComponent(results[2].replace(/\+/g, " "));
    }

    log('iFrame page loaded and script running.');

    /* From: https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#Example */
    window.OneSignal = window.OneSignal || [];

    var initOptions = {
        appId: '4cfd343b-63ee-4322-abb3-defded9e57ed',
        autoRegister: true
    };
    if (initOptions.appId === '200c4456-0ef9-4624-87c5-4267f0f928f3') {
        log("This is just a demo! Make sure to follow our HTTPS web push setup guide to change the initOptions hash!");
    }

    OneSignal.push(function() {
        /*
            We're subscribing for push notifications in general, but let's tag the user with the site he registered for.

            e.g.

            {
                'http://abc.com': true
            }

            In the future, the user's tag list will look like:

            {
                'http://abc.com': true,
                'https://test.anothersite.com': true,
                'http://blah.com': true,
            }

            ^ Representing all the sites he should receive notifications for, virtually separated by these tags.
         */
        var tags = {};
        tags[getUrlQueryParam('origin')] = true;
        OneSignal.sendTags(tags);
        OneSignal.init(initOptions);

        OneSignal.on('register', function() {
            OneSignal.getUserId()
                     .then(function(userId) {
                         log('A user entry has been created on OneSignal. Forwarding this event back to the host page, and closing the popup window.');
                         window.opener.postMessage({
                             command: 'doneSubscribing',
                             extra: {
                                 userId: userId
                             }
                         }, '*');
                         window.close();
                     });
        });
    });
</script>
</body>
</html>
    ```

6. Push notifications are subscribed to and displayed via a new browser feature called service workers. These are basically background workers that can still run code even when your site isn't running (and it's how notifications are displayed when your site isn't open). Service workers are a JavaScript file of regular JavaScript code (with special APIs). 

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