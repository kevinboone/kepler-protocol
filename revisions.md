
## 0.1c, May 2026

* Fixed some numbering errors
* Clarified that the "language" value in client requests is not 
  mandatory, as this raised concerns about fingerprinting
* Clarified that 4.7.1 applies when redirecting from a TLS to a plaintext request,
  as well as to other kinds of mixed content
* Clarified that 4.5.2 does not rule out the use of SNI specifically during
  a certificate exchange
* Clarified that a server is allowed to use a certificate issuer for 
  authorization, even though it must accept a self-signed certificate for the
  purposes of authentication
* Clarified that text in response headers should be encoded in UTF-8

## 0.1b, May 2026

* Added cache-control flowcharts and extended description

## 0.1a, May 2026

* First release

