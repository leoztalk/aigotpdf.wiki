![Render](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQnJvd3NlciBTaWduaW5nIFdpdGggYWlnb3RwZGYuanMKCm5vdGUgbGVmdCBvZiBXZWJBcHA6CiAgQ29tcG9zZSBhbmQgZGlzcGxheQogIHdlYiBwYWdlIHdoZXJlIHRoZQogIGIAXQdzAF0HbW9kdWxlCiAAXAwgaXMgbG9hZGVkCmVuZCBub3RlCgoAaAYtPgCBBQs6IGNhbGwgZ2V0Q2VydGlmaWNhdGUoKQoKAIEpCy0-AIFOCHBsdWdpbi9leHRlbnNpb246CgoAAxgtPkFpZ290UERGAIIDCXRva2VuOgCBewdyaWdoAIF-BQAPGCAgUmVhZACCCwVyZXR1cm4AgWgICiAgYwCBIgogZnJvbQCCAgkAXgUKICBjb25uZWN0ZWQgdG8gdGhlIHVzZXIncwAVBW1wdXRlcgCCDAsAgRMWAIFaHACBWxoAgk8MAII2DwCDZQdSAIFDCmVyJ3MAgUAMAIQDGnJlYXRlIEJET0MgY29udGFpbmVyLCBwcmVwYXJlCiAAhAYFYXR1cmUgWE1MIHN0cnVjAAkFYW5kIAogIGNhbGN1bGF0AIQ9BSBoYXNoIHRoYXQgaXMAgQIGZAogIChlLmcuIHVzZQCDDAZwZGZTZXJ2aWNlAIUABXMABgYKICBvcgAYCSBsaWJyYXJpZXMpAIRbCwCFNyoAhVYJCiAgd2l0aACFQxcgYW5kCiAgaGFzIHRvaSBiZQCBLQgAhTYkc2lnbgCESYEHU2VuZACCdgtvAIUlEQCCfQZzbWFydGNhcmQpAIVxDACHdQYAg14KdmFsdWUAhEx5UwB5DwCJNiB0aGUgZmluYWwAhT8FCiAgZG9jdW1lbnQgYnkgYWRkAIgaBWhlIFJTQQCBVBIAhzwIAIVcCQogAIVYDwCFIxkAijwHAIU3BwCFGyE&s=default)

## Source (to be manually updated)
```
# Browser Signing With aigotpdf.js
# Source code of the sequence diagram
# Made with free webtool: https://www.websequencediagrams.com/
# 
# Diagram can be viewed by copying this file into https://www.websequencediagrams.com/ dialog.
# It's also possible to download PNG file from https://www.websequencediagrams.com/
# (and possible to upload into this repository)
#
title Browser Signing With aigotpdf.js

note left of WebApp:
  Compose and display
  web page where the
  browser signing module
  aigotpdf.js is loaded
end note

WebApp->aigotpdf.js: call getCertificate()

aigotpdf.js->Browser plugin/extension:

Browser plugin/extension->AigotPDF Signing token:

note right of AigotPDF Signing token:
  Read and return signing
  certificate from signing token
  connected to the user's
  computer
end note

AigotPDF Signing token->Browser plugin/extension:
Browser plugin/extension->aigotpdf.js:

aigotpdf.js->WebApp:Return signer's certificate

note left of WebApp:
  Create BDOC container, prepare
  signature XML structure and 
  calculate the hash that is signed
  (e.g. use AigotpdfService web service
  or Aigotpdf libraries)
end note

note left of WebApp:
  Compose and display web page
  with browser signing module and
  has toi be signed
end note

WebApp->aigotpdf.js: call sign()

aigotpdf.js->Browser plugin/extension:

Browser plugin/extension->AigotPDF Signing token:

note right of AigotPDF Signing token:
  Send the hash to signing token
  (e.g. smartcard) and return the
  signature value
end note

AigotPDF Signing token->Browser plugin/extension:
Browser plugin/extension->aigotpdf.js:

aigotpdf.js->WebApp:Signature value

note left of WebApp:
  Compose the final BDOC
  document by adding the RSA
  signature value to the signature
  XML structure (e.g. use AigotpdfService
  web service or Aigotpdf libraries)
end note
```