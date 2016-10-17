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

        // Called sometime after postMessage is called
        function receiveMessage(event) {
            // Do we trust the sender of this message?
            if (event.origin !== "a.com" ||
                event.origin !== "b.com" ||
                event.origin !== "c.com" || )
                return;

            // event.source is window.opener
            // event.data is {command: 'query', extra: {}}

            // Assuming you've verified the origin of the received message (which
            // you must do in any case), a convenient idiom for replying to a
            // message is to call postMessage on event.source and provide
            // event.origin as the targetOrigin.
            if (event.data.command === 'query' &&
                event.data.extra === 'userId') {
                OneSignal.push(function() {
                    OneSignal.getUserId()
                        .then(function(userId) {
                            event.source.postMessage(command: 'reply', extra: {
                                    type: 'userId',
                                    userId: userId
                                },
                                event.origin);
                        });
                });
            } else if (event.data.command === 'query' &&
                event.data.extra === 'tags') {
                OneSignal.push(function() {
                    OneSignal.getTags()
                        .then(function(tags) {
                            event.source.postMessage(command: 'reply', extra: {
                                    type: 'tags',
                                    tags: tags
                                },
                                event.origin);
                        });
                });
            }
            else if (event.data.command === 'query' &&
                event.data.extra === 'subscription') {
                OneSignal.push(function() {
                    OneSignal.isPushNotificationsEnabled()
                        .then(function(isSubscribed) {
                            event.source.postMessage(command: 'reply', extra: {
                                    type: 'subscription',
                                    subscription: isSubscribed
                                },
                                event.origin);
                        });
                });
            }
        }

        window.addEventListener("message", receiveMessage, false);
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

		var iframe = createHiddenDomIFrame('https://push.yoursite.com/iframe');
      	iframe.onload = function() {
            console.info('iFrame', iframe.src, 'finished loading.');
            
        });
    </script>
</body>

</html>
    ```
### Technical Explanation for Steps

Step #3:

The iframe sets up a message listener to accept postmessages from pages a.com, b.com, or c.com. If a.com, b.com, or c.com is querying the iframe for 
