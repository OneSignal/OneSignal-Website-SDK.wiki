### Issue

For some Safari settings, Safari returns a ` SafariRemoteNotificationPermission {deviceToken: null, permission: "denied"}`.

### Initial Solutions / Workarounds

- Confusingly, some Safari configurations are completely correct, and when removing the Safari platform and re-creating it with the same settings, a valid deviceToken is subsequently returned and the permission prompt is shown
- Sometimes all icons need to be set in the package

### Debugging Attempts

1. Following instructions on [Troubleshooting Push Notifications](https://developer.apple.com/library/prerelease/content/technotes/tn2265/_index.html):

    ```
$ sudo touch /Library/Logs/apsd.log
$ sudo defaults write /Library/Preferences/com.apple.apsd APSWriteLogs -bool TRUE
$ sudo defaults write /Library/Preferences/com.apple.apsd APSLogLevel -int 7
$ sudo killall apsd
    ```

    Yields no output when directly calling `registerForPushNotifications()` to see the `Permission denied` error.

2. Opening Mac OS X's `Console.app` yields no output when directly calling `registerForPushNotifications()`.