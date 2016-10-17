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

What you've made: A subdomain to subscribe users on, and two blank pages to be used later on in this guide (e.g. /subscribe and /iframe).

2. Follow our [HTTPS web push setup guide](https://documentation.onesignal.com/docs/web-push-sdk-setup-https) for https://push.yoursite.com/subscribe. You should be able to subscribe yourself on https://push.yoursite.com/subscribe for now, just to know your initial integration is correct. The way users subscribe will be modified further down this guide, since users from each of your sites share the same subscription on https://push.yoursite.com/subscribe, and we have to differentiate users coming from a.com, b.com, and c.com.

3. 
