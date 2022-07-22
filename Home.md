# aigotpdf.js developer portal

## Library integrator: using aigotpdf.js
 * The library provides the `aigotpdf` object with a set of functions, as described in the [[API]] doc
 * There is also a small [[FAQ]] and [[BestPractices]] document

### Dependencies
- `Promise`
  - [Can I use](http://caniuse.com/#feat=promises)
  - [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
    - [Polyfill1](https://github.com/getify/native-promise-only)
    - [Polyfill2](https://github.com/jakearchibald/es6-promise)
- `Uint8Array`
 - [Can I use](http://caniuse.com/#feat=typedarrays)
 - [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array)
- WebCrypto recommended
 - [Can I use](http://caniuse.com/#feat=cryptography)
 - [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Crypto)

## Library developer: releasing & publishing
 * The main publishing point is Github
 * Releasing is manual, released (generated) files are also version controlled in the same repository (for Bower to work from the same repo)
 * Released files are published in the tagged commit and by Travis in the Github release
 * Versioning follows semantic versioning
 * Release tags are signed

## History

Relates to [WebCryptoAPI](http://www.w3.org/TR/WebCryptoAPI/) and [WebCrypto.Next](http://www.w3.org/2012/webcrypto/webcrypto-next-workshop/) but is meant for use with existing credentials and existing browsers and due to the nature of centrally issued credentials, ignoring [SOP (Same Origin Policy)](https://www.w3.org/Security/wiki/Same_Origin_Policy). Only use of pre-issued credentials, no provisioning like with [&lt;keygen&gt;](http://www.w3.org/TR/html-markup/keygen.html). The abstraction level exposed to application developer is WebCrytoAPI level, not [APDU](http://en.wikipedia.org/wiki/Smart_card_application_protocol_data_unit) level.

The purpose is to demonstrate the feasibility of a single unified API via different "browser-penetration" components.

## Todo and notes
- Enrich API with [WebIDL](http://www.w3.org/TR/WebIDL)
- Make sure https://www.w3.org/2001/tag/doc/promises-guide is followed
- Investigate https://www.w3.org/TR/webcrypto-key-discovery/
- communicate to http://html5apps-project.eu/standards-coordination/
- integrate localhost services, like 
    - [SCS](http://www.omatpysakit.fi/tester/) ([Specification PDF](http://www.omatpysakit.fi/tester/HTML5-and-Digital-Signatures-2014-10-13.pdf)) from Finland
    - German [TR-03124](https://www.bsi.bund.de/DE/Publikationen/TechnischeRichtlinien/tr03124/index_htm.html) ?
- Other plugins
    - [[Backends-SignWiseAPI]] (application/x-signwiseplugin and Chrome extension)

## On-host components
- Some "native" code needs to be present on the host platform for talking to the hardware, be it a browser plugin or local web service or browser itself or something else. The implementation details are left to component developers but generic implementation suggestions are given and the adapter framework described. The purpose of the API is to provide for "portable web code".
- Essentially all the relevant on-host components have a "NAT-traversal" nature, meaning that they enable to connect endpoints (web applications and pre-issued keys on a smart card) which browser vendors would not like to allow.
- The de facto standard for extending browser capabilities has been [NPAPI](http://en.wikipedia.org/wiki/NPAPI) which is showing its age and is being actively abandoned by browser vendors (together with other relicts like Java applets). 

## Background reading:
- http://polycrypt.net/
- http://www.firebreath.org/display/documentation/Browser+Plugins+in+a+post-NPAPI+world
- http://www.chromium.org/developers/npapi-deprecation
- proposal for WebCrypto from Microsoft - https://www.w3.org/2012/webcrypto/wiki/images/d/dd/CertAndKey_Management_Requirements_for_WebCrypto_microsoft.pdf
- another sensible proposal for signatures on the web - http://www.w3.org/2012/webcrypto/webcrypto-next-workshop/papers/Using_the_W3C_WebCrypto_API_for_Document_Signing.html
- OASIS DSS - http://docs.oasis-open.org/dss-x/localsig/v1.0/csprd02/localsig-v1.0-csprd02.html
  - 1.7.3.1 Introduction of a User Agent unfortunately states that: This profile does not specify how the User Agent obtains the digital signature value: it is left to the implementers.
- What it is all about - connecting to native in a better way than NPAPI: https://cyberphone.github.io/openkeystore/resources/docs/web2native-bridge.pdf