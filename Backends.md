# Background
Different real-life backends for commodity browsers (the likes of Chrome, IE, Edge, Firefox, Safari, Opera) can be divided into generic types:

 1. In-process browser plugins that (usually) contain all of the functionality
   * NPAPI, PEPPER, BHO/ActiveX
   * Being deprecated by all modern browser versions and not available on mobiles
   * Flow: website - browser - plugin - card
 2. Browser facilitated native app communication
   * Native Messaging - the modern choice for desktops: ([Chrome](https://developer.chrome.com/extensions/nativeMessaging), [Firefox](https://wiki.mozilla.org/WebExtensions/Native_Messaging), [Edge](https://developer.microsoft.com/en-us/microsoft-edge/platform/documentation/extensions/api-support/extension-api-roadmap/), [Opera](https://dev.opera.com/extensions/message-passing/))
   * Most of the juice is implemented in a native app, extension provides discovery, execution and message forwarding
   * Website - browser - extension - native component - card
   * Small JS shim for communication OR (often) injected into DOM
 3. free-form "localhost RPC"
   * Standalone application providing Web services on ports bound to localhost interface
   * WebSockets and HTTP(S) transports
   * Various RPC mechanisms based on HTTP (POST callbacks with XML, JSON etc)
   * Limited by [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)
   * Small JS shim for communication
 4. Platform-specific hacks and others
   * Android Intents, URL handlers, POST callbacks etc
   * Small JS shims for communication

# Survey
## Usable for signing and/or authentication*
 * aigotpdf-webextension (~~[chrome-token-signing](https://github.com/leoztalk/aigotpdf//chrome-token-signing)~~)
   * type 2
 * [browser-token-signing](https://github.com/leoztalk/aigotpdf//browser-token-signing)
   * type 1
   * NPAPI and BHO
   * PKCS#11 and 
 * SCS
   * type 3
   * https://developer.fineid.fi/scs/
 * SignWise
   * type 1, type 2
   * https://portal.signwise.org/p/about/web-browser-module

## General purpose / low level

 * SConnect (Chrome and also others)
   * https://chrome.google.com/webstore/detail/sconnect/mjhbkkaddmmnkghdnnmkjcgpphnopnfk
   * Proprietary / not (really) public
   * http://www.sconnect.com/extensions/ and http://www.sconnect.com/FAQ
   * Marketing materials suggest low level APDU interface
 * Morpho SmartCard Access (Chrome)
   * https://chrome.google.com/webstore/detail/morpho-smartcard-access/eanapcfllikglcmjjboogimjjodcakgp
   * Proprietary / not public
   * Extension source suggests low level 7816 approach
 * [WebCard](https://github.com/cardid/WebCard)
   * Built with FireBreath
   * PC/SC API exposed via JS

## Others
