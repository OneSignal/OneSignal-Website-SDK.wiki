### Issue

For some Safari settings, Safari returns a ` SafariRemoteNotificationPermission {deviceToken: null, permission: "denied"}`.

### Initial Solutions / Workarounds

- Confusingly, some Safari configurations are completely correct, and when removing the Safari platform and re-creating it with the same settings, a valid deviceToken is subsequently returned and the permission prompt is shown
- Sometimes all icons need to be set in the package