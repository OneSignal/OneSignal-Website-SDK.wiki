### Introduction

Web push is not supported on insecure non-HTTPS sites. As a workaround, we and other push providers simulate web push on HTTP sites by opening a popup to a subdomain of our own secure site (e.g. https://*subdomain*.onesignal.com). 

Users are then subscribing to https://*subdomain*.onesignal.com, and not subscribing to the parent HTTP site it self. This is why notifications are displayed as being from *subdomain*.onesignal.com.

