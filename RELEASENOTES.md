## 0.32.0









feature: add NSURL -mulleData to fetch URL content via scheme handlers

* new `- (NSData *) mulleData` on `NSURL` dispatches to the registered scheme handler's `openURL` selector and returns the fetched data, or nil when the scheme has no handler or no opener
* `NSData (NSURL)`'s `+dataWithContentsOfURL:` / `-initWithContentsOfURL:` now load through `-mulleData`, so they are no longer limited to `file:` URLs
* `struct MulleURLSchemeHandler` gains an optional `openURL` selector returning `NSData`



* framework sources can now be emitted and built by the mulle-objc C emitter (`--mulle-objc-emit-c`)
* HTTP header-name and URL path constant macros now expand correctly when emitted



* **BREAKING** remove the MulleCurl HTTP/HTTPS engine and the MulleWebClient convenience categories; `MulleCurl`, `MulleCurlParser` and the `MulleCurl (NSURL)`/`(JSON)` API are no longer provided
* library no longer pulls in libcurl or OpenSSL, keeping the dependency graph light for consumers that only need `NSURL` and the other Foundation helpers
* MulleCurl and MulleWebClient continue as separate projects built on top of MulleWebFoundation


## 0.31.0

Various small improvements
