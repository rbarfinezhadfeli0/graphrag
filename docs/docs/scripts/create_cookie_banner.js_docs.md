# Documentation: docs/scripts/create_cookie_banner.js
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 581 bytes

## Metadata

- **Path**: `docs/scripts/create_cookie_banner.js`
- **Extension**: `.js`
- **Lines**: 18
- **Characters**: 581

## Original Source

```js
function onConsentChanged(categoryPreferences) {
	console.log("onConsentChanged", categoryPreferences);        
}


cb = document.createElement("div");
cb.id = "cookie-banner";
document.body.insertBefore(cb, document.body.children[0]);

window.WcpConsent && WcpConsent.init("en-US", "cookie-banner", function (err, consent) {
	if (!err) {
		console.log("consent: ", consent);
		window.manageConsent = () => consent.manageConsent();
		siteConsent = consent;          
	} else {
		console.log("Error initializing WcpConsent: "+ err);
	}
}, onConsentChanged, WcpConsent.themes.light);
```

## Overview

This is a .js file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

