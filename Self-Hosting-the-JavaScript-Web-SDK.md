## Don't Host It Yourself If You Don't Need To

From time to time, we add new features and bug fixes to our SDK. Changes are always backwards compatible, so you won't receive errors if you don't update, but you wouldn't be able to take advantage of the new features and fixes either.

If you choose to use our CDN-hosted version, we make the best effort to configure easy rollbacks in events of things not working. We host this file on Cloudflare's international CDN with a 2 or 3 days browser cache duration. OneSignal is used widely enough that many users will already have this file in their browser cache when they visit a new client's website. In cases where we plan to make an update to it in the near future, we will sometimes temporarily lower the browser caching duration so that the previous version is promptly expired much sooner.

## Technical Instructions

- Web SDK releases are tagged by version (an incrementing integer) (e.g. `v120085`)
- [Browse tags online using GitHub](https://github.com/OneSignal/OneSignal-Website-SDK/tags) or through the Git command line tool. When browsing online, select the latest tag and download the source
- The release should be available in `<repository root>/dist`
- See the `README.md` file in `<repository root>/dist`, and the instructions below

### HTTPS Web Push Integrations

1. When referencing the OneSignal SDK in your source code, replace:

    ```html
    <script src="https://cdn.onesignal.com/sdks/OneSignalSDK.js" async="async"></script>
    ```

    with your own copy, e.g.:

    ```html
    <script src="https://yoursite.com/assets/OneSignalSDK.js" async="async"></script>
    ```

2. Modify *both* `OneSignalSDKWorker.js` and `OneSignalSDKUpdaterWorker.js` identically, replacing:

    ```js
    importScripts('https://cdn.onesignal.com/sdks/OneSignalSDK.js');
    ```

    with your own copy. Any valid URL (a relative URL to your site, an absolute URL to a CDN) is fine here, e.g.:


    ```js
    importScripts('https://yoursite.com/assets/OneSignalSDK.js');
    ```

    - The files `OneSignalSDKWorker.js` and `OneSignalSDKUpdaterWorker.js` should still:
         - Have the same file names
         - Be accessible from the root of your site, and not a subfolder

      If you'd like to move the worker file locations, please see [Can the worker files be served from a subfolder of my site?](https://documentation.onesignal.com/docs/web-push-sdk-setup-https#section-can-manifest-json-onesignalsdkworker-js-and-onesignalsdkupdaterworker-js-be-served-from-a-subfolder-of-my-site-).