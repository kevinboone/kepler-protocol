# The Kepler network protocol specification

Version 0.1c, May 2026

This document is placed in the public domain under the terms of the
[Creative Commons CC0 1.0 Universal Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).

## Abstract

This document specifies the Kepler protocol for file transfer. Kepler can be
thought of as an incremental improvement over Gemini [GEM], as Gemini is an
incremental improvement over Gopher [RFC1436]. Neither protocol is intended to
be a stripped-down HTTP [RFC7230].  Kepler can serve arbitrary content with
specific MIME types [RFC2045], but is most frequently used to serve lightweight
hypertext documents of various types, and their supporting media.

Kepler, like Gemini, is intentionally inflexible and difficult to extend. It
provides no mechanism to add arbitrary metadata to requests and responses,
without a complete re-implementation of all clients and servers. What Kepler
primarily adds to Gemini are the features necessary for documents to be cached
robustly after retrieval. Unlike Gemini, however, Kepler does not mandate TLS
encryption. 

## Definitions 

The terms "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [BCP14]. 

A _server_ is any hardware or software upon which a client may make a request.
A proxy is a "server" in this sense.

A _final server_ is the server that hosts content or services requested by
the client. That is, it is not a proxy.

The term _client_ refers to any hardware or software that interacts with a
Kepler server. Indexers, proxies, and aggregators are all "clients" in this
sense.

The term _end-user client_ refers specifically to software that presents
information to a human operator.

A _document_ is the data that a client requests from a server, regardless of
its length or composition.

In the context of a proxy, _downstream_ refers to a final server, or another
proxy closer to the final server. _Upstream_ refers to the end-user client, or
some proxy closer to that client.

A response from a server is _valid_ if it can be parsed, and contains
information that is expected in the current context. 

A response from a server is _invalid_ if it cannot be parsed, or it contains
data or metadata that is unexpected.  

A request _fails to complete__ on a server if the client could not contact the
server or, if it does, the request times out; or if the response is invalid in
the sense defined above.

A request is _completed_ if the client contacts the server, and receives a
response that is _valid_, even if the response signals an error condition.

A response _succeeds_ if it results in a status-20 "success" response from the
server which is followed by a document -- whether the client transfers the
whole document or not. 

A response _fails_ if it does not result in a status-20 response, whether or
not it completes. 

A document is _fresh_ if, at the time of making a request, its expiry date is
after the current time.

A document is _expired_ if it is not fresh, as defined above.

## 1 Connection behaviour and addressing 

### 1.1 ports

1.1.1 By default, plaintext Kepler is served on port 2009, and TLS-encrypted
Kepler is served on port 10009.

### 1.2 Request/response semantics

1.2.1 A Kepler transfer takes place within a single TCP/IP session and, when
using TLS encryption, a single TLS session. The client initiates a connection
-- which might include a TLS handshake -- and sends its request. The server
sends a response, then closes the connection.

1.2.2 At most one document can be transferred in a session, but there is no
limit on the size of this document (it may even be unbounded). 

1.2.3 Unless the document size is unbounded or unknown, the server MUST close
its connection to the client once it has sent a complete response. The server
MUST clear down the TLS session before closing the TCP/IP session if it is
practicable to do so, using the TLS `close_notify` mechanism.

1.2.4 The client SHOULD read data until the server closes the connection. Even
when the client knows the amount of data the server is going to send, it SHOULD
still wait, and allow the server to close the connection, which should be
immediately after the client has read the last byte.

1.2.5 However, the server MUST tolerate a situation in which the client closes
its connection prematurely, whether as part of normal operation or because of
an error. 

1.2.6 A server MAY impose a limit on the time taken for the client's download.
A client MAY impose a limit on the time taken to establish a connection. 

## 2 Requests

### 2.1 General

2.1.1 The client's request consists of an absolute URI followed by a single
space, then an integer `last_cached` time, then a space, then a language code,
then a CR (character 13) and LF (character 10). The augmented BNF [STD68] for
this sequence is:

```
request = absolute_URI last_cached language CRLF

        ; absolute_URI      from [STD66]
        ; last_cached       seconds from the Unix Epoch
        ; language          from [RFC7231]
        ; CRLF              from [STD68]
```

### 2.2 URIs 

2.2.1 Documents and services are addressed in Kepler using URIs as described in
[STD66], but with the following modifications:

- the schemes used are "kepler" and "keplers", for plaintext and TLS transactions
  respectively;

- the "userinfo" portion of a URI MUST NOT be used;

- an empty path component, and a path component of "/" are equivalent, and
  servers MUST treat them as such; 

- the "port" component of the URI defaults to 2009 for `kepler` and 10009 for
  `keplers`;

- clients MUST NOT use URIs containing fragments.

2.2.2 The server MUST reject requests where the URI 

* contains a userinfo portion; 
* contains a fragment;
* is more than 1024 bytes long.

### 2.3 Interpretation of last\_cached

2.3.1 If the client maintains a cache, it MUST set the `last_cached` value so
as to manage caching behaviour, as explained in the Cache control section 
below. If the client does not cache, it MUST set `last_cached` to zero,
or to '-1' if the end user has requested a forced reload of the document.

### 2.4 Interpretation of 'language'

2.4.1 The `language` value in the request is the user's preferred language(s),
following the format defined in section 5.3.5 of the HTTP 1.1 specification
[RFC7231], but with the following changes:

* there MUST be no whitespace between the components of the language list;
* there is no need for a 'fallback' language, since this specification
  expressly allows a server to substitute a language if the preferred
  ones are unavailable. 

See also section 8: "Internationalization", and 8.1.2 in particular.

## 3 Responses

### 3.1 General

3.1.1 The first part of the server's response is a header containing a
two-digit status code and, optionally, some additional information, followed by
a CR and an LF.  The header may be followed immediately by the content
requested by the client. 

3.1.2 The response header MUST be UTF-8 encoded text and MUST NOT begin with a
byte-order mark (BOM). 

3.1.3 The following BNF summarises all the valid response headers. 

```
respone = input / success / redirect / tempfail / permfail / auth / unchanged

        input     = "1" DIGIT [SP prompt]      CRLF
        success   = "2" DIGIT SP length updated expires mimetype CRLF body
        redirect  = "3" DIGIT SP URI-reference CRLF
                        ; NOTE: [STD66] allows "" as a valid
                        ;       URI-reference.  This is not 
                        ;       valid in a redirection.
        tempfail  = "4" DIGIT [SP errormsg]    CRLF
        permfail  = "5" DIGIT [SP errormsg]    CRLF
        auth      = "6" DIGIT [SP errormsg]    CRLF
        unchanged = "7" DIGIT SP expires       CRLF

        prompt    = 1*(SP / VCHAR)
        mimetype  = type "/" subtype *(";" parameter)
        errormsg  = 1*(SP / VCHAR)
        body      = *OCTET

        VCHAR    =/ UTF8-2v / UTF8-3 / UTF8-4
        UTF8-2v  = %xC2 %xA0-BF UTF8-tail ; no C1 control set
                 / %xC3-DF UTF8-tail

        length   = [-]*DIGIT
        updated  = [-]*DIGIT

        ; URI-reference from [STD66]
        ;
        ; length         integer
        ; last_updated   integer timestamp
        ; expires        integer timestamp
        ;
        ; type           from [RFC2045]
        ; subtype        from [RFC2045]
        ; parameter      from [RFC2045]
        ;
        ; CRLF           from [STD68]
        ; DIGIT          from [STD68]
        ; SP             from [STD68]
        ; VCHAR          from [STD68]
        ; OCTET          from [STD68]
        ; WSP            from [STD68]
        ;
        ; UTF8-3         from [STD63]
        ; UTF8-4         from [STD63]
        ; UTF8-tail      from [STD63]
```

3.1.4 The VCHAR rule from [STD68] is extended to include the non-control codepoints
from Unicode (and encoded as UTF-8 [STD63]).

3.1.5 Response status code range from 10 to 79 inclusive, but not all
values are used. They are grouped such that a client can use the first digit
alone to handle the response; the second digit further clarifies the
status. It is RECOMMENDED that clients use the additional digit when
deciding how to respond.  Servers MUST NOT send status codes that are not defined.

3.1.6 There are seven groups of status codes:

```
    10-19 Input expected
    20-29 Success (a document follows)
    30-39 Redirection
    40-49 Temporary failure
    50-59 Permanent failure
    60-69 Authentication required
    70-79 Cache control
```

3.1.7 A client MUST reject any response with a status code not defined in this
specification. A proxy MUST send a response with status 43 (proxy error). 
And end-user client MUST warn the user.

3.1.8 Where the response header contains a user prompt or an error message,
the server SHOULD, in practicable, provide it in the user's prefer language,
as signalled in the `language` value in the request.

3.1.9 For the avoidance of doubt: error messages and input prompts must
be encoded using UTF-8. The encoding of a body is indicated by the
MIME type in the response header.

### 3.2 Status 10-19: Input expected

3.2.1 This group of responses indicates that the server expects user input. 

```
        input  = "1" DIGIT [SP prompt] CRLF
        prompt = 1*(SP / VCHAR)
```

3.2.2 An end-user client MUST use the text after the status code, if there is
any, to prompt the user.  If the user provides the information requested, the
client SHOULD make a subsequent request for the same URI, with the user input
included as the query portion. 

3.2.3 The behaviour of other kinds of client is undefined. Probably these
clients should ignore the response entirely.

3.2.4 For consistency, the client MUST send the `last_cached` field in its
subsequent request, but MUST set it to zero. 

3.2.5 Spaces in the user input MUST be encoded as '%20'.  

3.2.6 Clients SHOULD allow for the entry of input composed of multiple lines.
In such cases the line-breaks in the user input SHOULD be encoded as '%0A'.
Servers SHOULD recognise both '%0A' and '%0D%0A' as line-breaks.
 
3.2.6 If a client receives a 1x response to a URI that already contains a query
string, the client MUST replace the query string with the user's input when
making the new request. For example, if this URI results in a 10 response:

```
        keplers://example.net/search?hello
```

The client will send as a request:

```
        keplers://example.net/search?the%20user%20input
```

and not, for example:

```
        keplers://example.net/search?hello&the%20user%20input
```

3.2.7 Status "10" denotes input with no special handling. The client MUST
prompt a user for input and repeat the request as outlined about.

3.2.8 Status "11" denotes "sensitive" input.  The  server is indicating that
the input is likely to be sensitive, such as a password.  End-user clients MUST
present the prompt as with status code 10, but the user's input SHOULD be
concealed from view in some manner that is appropriate for the client. Proxies
should behaves as for status "10". 

### 3.3 Status 20-29: Success

3.3.1 This response indicates that the server has content to send to the
client. The content will directly follow the response header.

```
success = "2" DIGIT SP content_length last_updated expires mimetype CRLF body
        content_length = [-]*DIGIT
        last_updated   = [-]*DIGIT
        expires        = [-]*DIGIT
        mimetype       = type "/" subtype *(";" parameter)
        body           = *OCTET

        ; content_length       integer 
        ; last_updated         integer timestamp
        ; expires              integer timestamp
```

3.3.2 The 'content-length' field of the response indicates the size in bytes of the
data to follow.  If the server does not know the length at the time of sending
the response header, it MUST send '-1'. However, in circumstances where it is
feasible for the server to determine the length, it SHOULD send the correct
value, and end-user clients SHOULD use it to indicate to the user the progress
of the transfer. Clients MAY use this value in such other ways as will 
assist the user. 

3.3.3 If the server does send the length, it MUST provide exactly that much data to
the client, and then close its connection.

3.3.4 The `last_updated` field indicates when the content was last updated on
the server, expressed as seconds after the Unix Epoch. The server SHOULD send
an accurate timestamp in circumstances where it can determine one, and where
the request is idempotent; but it MAY legitimately send '-1' as the 'updated'
field in all responses.  If the value is greater than zero clients, including
proxies, MAY use it for making heuristic decisions about caching.

3.3.5 If the request is not idempotent, the server MUST send '-1' for
`last_updated`, so the client knows that the response should not be cached. 

3.3.6 The `expires` value in the success response indicates the time at which
the client should consider the document stale. When proxies are in use, the
`expires` value might indicate a date in the _past_. The client MUST warn the
user if it receives such a response, and SHOULD revalidate the document at a
later time.

3.3.7 The body of the response is generally not governed by this specification,
because its format depends upon the type of content being served. 

3.3.8 However, when the MIME type of the content is any subset of "text" (including
"text/gemini" and "text/markdown"), and the content is Unicode with any
encoding, the body SHOULD NOT begin with a BOM. Instead, the encoding should be
communicated to the client through the "charset" parameter appended to the MIME
type. If a body declared to be a text document begins with a BOM, end-user
clients SHOULD ignore it when parsing the document.

3.3.9 The response body is just raw content, text or binary, as with Gemini
[GEM].  Kepler defines no support for compression, chunking or any other kind
of content or transfer encoding. 

3.3.10 The server closes its end of the connection after the final byte if the
body -- there is no "end of response" marker.

3.3.11 When the response body has one of the "text/" MIME types, end-user
clients that display these documents MUST accept both CRLF and LF as
line-breaks markers.

3.3.12 If an end-user client does not handle the content itself, it should
allow the user to carry out some useful action, such as saving it to storage. 

3.3.13 Nothing in this specification should be taken to imply that an
end-user client must, or should, be able to handle any particular
type of content.

### 3.4 Status 30-39: Redirection

3.4.1 These responses indicate that the client should retrieve the content from
some other location, or using a different protocol. 

```
        redirect = "3" DIGIT SP URI-reference CRLF
                        ; NOTE: RFC-3987 allows "" as a valid
                        ;       URI-reference.  This is not 
                        ;       valid for redirection.
```

3.4.2 The URI-reference can be absolute or relative. If absolute, it can
reference the same host or a different host. 

3.4.3 A server MAY redirect from a `kepler` URI to a `keplers` URI and _vice
versa_. Redirecting to non-Kepler protocol is generally NOT RECOMMENDED, but
redirecting to a Gemini or Gopher server may be appropriate in some
circumstances. 

3.4.4 If a server sends a redirection in response to a request with a query
string, the client MUST NOT apply the query string to the new location.
However, the server MAY include a query string in its URI-reference. 

Clients MUST limit the number of redirections they follow to five. 

3.5.5 Status 30: Temporary redirection

The redirection is temporary, and the client SHOULD in future request the
content with the original URI.

3.5.6 Status 31: Permanent redirection

The location of the content has changed permanently. Clients SHOULD use the new
location to retrieve the content in future.

### 3.6 Status 40-49: Temporary failure

3.6.1 This status indicates that the request has failed, and there will be no
response body.  However, the server expects the failure to be short-lived; 
the same request might succeed later.

```
        tempfail = "4" DIGIT [SP errormsg] CRLF
        errormsg = 1*(SP / VCHAR)
```

End-user clients SHOULD display a localized description of the failure.  The
server MAY provide an error message in its response and, if it does, an
end-user client MAY display it, or otherwise use it to assist the user.  There
are five status codes in this category.

3.6.2 Status 40: Unspecified temporary failure 

The server MUST respond with this status if none of the others in the category
are more appropriate.

3.6.3 Status 41: Server unavailable

The server is temporarily unavailable due to overload or maintenance (cf HTTP
503).

3.6.4 Status 42: 'CGI error'

Some process for generating dynamic content failed unexpectedly, or timed out
before producing a response.

3.6.5 Status 43: Proxy error

A proxy request failed because the server was unable to complete a transfer
with the downstream host (cf HTTP 502, 504).

3.6.6 Status 44: Slow down

The server is broadly available, but under too much load to satisfy the
client's requests at present.  The client SHOULD double its interval between
requests, and continue to do so until it receives some response other than
status 44.  

### 3.7 Status 50-59: Permanent failure

3.7.1 The request has failed, and there will be no response body. The client SHOULD
NOT retry the request in the short term, because it will probably fail again. 

```
        permfail = "5" DIGIT [SP errormsg] CRLF
        errormsg = 1*(SP / VCHAR)
```

End-user clients SHOULD display a localized description of the failure to the
user.  The server MAY provide an optional error message in its response and, if
it does, the client MAY display it, or otherwise use it to assist the user.
There are five status codes in this category.

3.7.2 Status 50: General permanent failure

This is the general permanent failure status. The server MUST send it if none
of the other codes in this category describe the problem better.

3.7.3 Status 51: Not found

The requested resource could not be found at this time, and no further
information is available to explain why. The content may be available again at
some later time, but this cannot be guaranteed (cf HTTP 404).

3.7.4 Status 52: Gone

The requested resource is no longer available, and will not be available again.
Search engines and similar tools should remove this resource from their
indices. Content aggregators should stop requesting the resource and convey to
their users that the subscribed resource is gone (cf HTTP 410).

3.7.5 Status 53: Proxy request refused

The request was for a resource at a domain not served by the server, and the
server does not accept proxy requests. The server MUST NOT return this status
in situations where a downstream proxy refused the request: this situation is
covered by status code 43. 

3.7.6 Status 59: bad request

The server was unable to parse the client's request, presumably due to a
malformed URI, or violation of a constraint in 2.2.2. 

### 3.8 Status 60-69: Authentication expected 

3.8.1 These responses will only be returned when using the TLS-encrypted `keplers`
protocol.  They indicate that the client did not provide a certificate, or
provided one that was inadequate in some way.

```
        auth     = "6" DIGIT [SP errormsg] CRLF
        errormsg = 1*(SP / VCHAR)
```

3.8.2 End-user clients SHOULD use whatever information the server returns to advise
the user of the problem and the suggested action. If the server returns an
error message, the client MAY use it to guide the user. In general, a client
SHOULD NOT try to correct this problem itself by, for example, generating a
certificate automatically.

There are three status codes in this category.

3.8.3 Status 60: Certificate required

Access to the content requires a client certificate, and the client did not
provide one. The client SHOULD NOT repeat the request without a certificate. A
server MAY require a certificate only for specific paths, and it MAY ask for a
different certificate for each path. 

3.8.4 Status 61: Certificate not authorized

The client provided a certificate, but it did not permit access to the
requested resource. The problem is not with the certificate itself, which may
be authorised for other resources. The client SHOULD NOT repeat the request
without allowing the user to try to correct the problem. 

3.8.5 Status 62: Certificate not valid

The supplied client certificate was not valid, regardless of the requested
resource. For example, the current date and time might be outside the
certificate's validity period, or there might be some other violation of x.509
standards. Servers MUST NOT reject a certificate because it is self-signed, but
MAY reject it because of evidence of tampering. An end-user client MUST report
this problem to the user.

### 3.9 Status 7x: Cache control

3.9.1 At present, only status 70 is used.

```
        auth     = "7" DIGIT SP expires CRLF

        ; expires        integer timestamp
```

This status indicates that the server believes the client has the most recent
version of the document it requested.

3.9.2 A server MUST NOT respond with this status if the client did not provide
a `last_cached` value greater than zero in its request. 

3.9.3 A server MAY respond with this status if the `last_cached` value corresponds
to a time the same as or later than the time the document was last updated on
the server.

3.9.4 A server MAY use this status for dynamically-generated content if it is
sure that the request is idempotent. If there is any doubt -- and there usually
will be -- the server SHOULD send the full document in a "success" response
instead.

3.9.5 If the server returns this status, it MUST send a new value or estimate
for the document's expiry, or "-1" if it can not.

3.9.6 When an end-user client receives this response, it MAY present its cached
version of the document to the user. A client that caches SHOULD update its
cache to take account of the new expiry date for the document.  Alternatively,
the client MAY repeat the request with `last_cached=-1`, but it SHOULD NOT do
this without specific user intervention.

## 4 The use of TLS

### 4.1 General

4.1.1 A Kepler server MAY support TLS or plaintext communication, or both. 

4.1.2 It is RECOMMENDED that Kepler client support both TLS and plaintext communication. 

4.1.3 An end-user client MAY send information collected from the user in the clear
(that is, using the plaintext `kepler` protocol). However, because this a
security and a privacy hazard, the client MUST warn the user if it is about
to do so.

### 4.2 Certificate validation 

4.2.1 Clients and servers SHOULD make basic checks of certificate validity.  In
particular, both SHOULD ensure that the other party's certificate has not
expired. 

4.2.2 Servers and clients MUST accept both self-signed and CA-signed
certificates for the purposes of authentication.  Both SHOULD, however, take
reasonable steps to detect unusual use of a certificate, such as a change in
the certificate associated with a particular host. 

4.2.3 An end-user client MAY proceed with a request if the server's certificate
is problematic in some way, but it SHOULD confirm this action with the user. 

4.2.4 Notwithstanding 4.2.2, the fact that a server must accept self-signed
certificates for _authentication_ does not preclude it using issuer
information for _authorization_.

### 4.3 Minimum version requirements

4.3.1 `keplers` clients and servers MUST support TLS 1.2, and SHOULD support
TLS 1.3.  End-user clients SHOULD warn their users against using a client
certificate with a TLS 1.2 server, as the certificate will be sent in the
clear. However, the client MAY make the request if the user allows.

### 4.4 Closing TLS connections

4.4.1 Clients SHOULD safely handle a situation where the server does not use
`close_notify` properly (such as a low level socket error that closes the
socket without properly terminating the TLS connection). An end-user client
SHOULD notify the user of such an occurrence.

### 4.5 Server Name Indication (SNI)

4.5.1 A Kepler server that supports TLS encryption MUST accept client connections
without SNI. 

4.5.2 A Kepler server that supports TLS must not change its behaviour according
to whether the client provides SNI, except insofar as certificate exchange is
concerned.

4.5.3 A Kepler client MAY provide SNI, but it is not required to. 

### 4.6 Non-equivalence of URIs

4.6.1 Clients MUST NOT assume that a `kepler` URI and a `keplers` URI that
differ only in the 'scheme' part pertain to the same resource even though, in
practice, they usually will. A server is not required to support both protocols
and, when it does, it MAY redirect from one to the other. Moreover, when a host
supports both `kepler` and `keplers`, it MAY use different server applications
to do so.  There is no mechanism by which the server administrator can be
absolutely certain that URIs with the same path always correspond to the same
resource.

4.6.2 If a client caches responses, it SHOULD maintain independent cached
versions for plaintext and encrypted versions of the same URI path, unless it
is certain (e.g., by matching checksums) that they relate to the same document.

### 4.7 Mixed TLS and plaintext content

4.7.1 If an end-user client makes a request using the encrypted `keplers`
protocol, it MUST NOT make further requests arising from that request
using any plaintext protocol without warning the user.

4.7.2 For the avoidance of doubt: 4.7.1 applies when the client receives
a redirection from a TLS-encrypted resource to a plaintext resource. 

## 5 Proxies

### 5.1 General requirements for proxies

5.1.1 A Kepler request MAY be routed to the final server through one or more proxies.
End-user clients that support this mode of operation SHOULD indicate to the
user that proxies are in use, if this is known. 

5.1.2 For the avoidance of doubt: not supporting proxies does not make an
end-user client non-compliant with this specification.

5.1.3 A Kepler server MAY be a final server for some content, and a proxy 
for others. 

5.1.4 Except as detailed in 5.1.5 below, a proxy MAY make a request using a
different protocol than the one the client is using to communicate with the
proxy. For example, a proxy may serve Kepler clients, but communicate
downstream using HTTP. If it does this, a proxy MUST either maintain Kepler
caching semantics, or not attempt to cache.

5.1.5 Notwithstanding 5.1.4, a proxy MUST NOT terminate a TLS session
and forward the request using any plaintext protocol. For example,
it may not decrypt a client's `keplers` session, and forward the
request using plaintext `kepler` or `http`. 

5.1.6 A proxy MAY forward a TLS session in a pass-through manner, that
is, without decrypting it. A proxy that does this will not be able to
cache, because it will not have access to the data in transit.

5.1.7 A proxy MUST NOT attempt to cache any request or response
where the session is authenticated in any way (e.g., carrying a client
certificate). 

5.1.8 For the avoid of doubt: nothing in this specification forbids a proxy
from decrypting and re-encrypting a TLS-encrypted conversation, in order to
cache content, or for any other purpose. However, such a mode of operation is
unlikely to be acceptable to system administrators, or to knowledgeable
end-users, who expect a TLS session to offer end-to-end encryption. 

### 5.2 Caching considerations for proxies

5.2.1 A proxy MAY implement a cache of responses. If it does, it MUST be capable of
caching not only the body of the response, but also the `last_updated` and
`expires` metadata. It MUST also be capable or storing the time at which it
stored the response in its cache. See s.6 "Cache control" for more
information.

### 5.3 Access control considerations for proxies

5.3.1 A proxy MAY restrict access to specific clients on the basis
of IP number.

## 6 Cache control

6.1 General

6.1.0 Caching is OPTIONAL for all clients, proxies, and final servers.  

### 6.2 Interpretation of 'last\_cached' in requests

6.2.1 Except where noted, this section applies to all clients, including proxies.

6.2.2 A `last_cached` value greater than zero indicates the time at which a
caching client last stored or updated the document. Servers and proxies
may return a 70 (unchanged) response if the document has not changed
since that time.

6.2.3 A `last_cached` value of zero indicates that the client (which may be a
proxy) does not have a copy of the requested document in its cache.  A proxy or
server MUST return a document, or an error code to indicate why it could not. A
proxy MAY return a stale document, if it cannot contact the appropriate
downstream server, and it has the document in its cache. The `expires` value in
its response will tell the client that the document is stale. A client MAY
choose to display it, with a warning, or discard it.

6.2.4 A `last_cached` value of `-1` indicates that the client (which may be a
proxy) requires the latest version of a document, from the final server, and
not from a cache. A proxy MUST NOT return a document from its cache, unless it
has reason to be certain that there is no later version on the final server.  

### 6.3 Caching considerations for final servers

6.3.1 The status 20 (success) response header includes two metadata values
appropriate to caching: `last_updated` and `expires`.  Both are long integers
representing seconds since the Unix Epoch.  Final servers SHOULD set these to
appropriate values if they can.  Where they can not, either or both MAY be set
to '-1'.

6.3.2 If the final server is sending a file from its own storage, it MAY use
the file's last-modified timestamp as the `last_updated` value. If the content
is dynamically generated, the time of generation is an appropriate
`last_updated` value. 

6.3.3 Servers MAY use heuristic methods to estimate the value of `expires` and,
in many cases, will have no alternative. 

6.3.4 It is RECOMMENDED that servers set `expires` to a heuristic estimate,
rather than setting it to "unknown" (-1). Clients, after all, are free to
refresh their displays by making a request with `last_cached=0` or even
`last_cached=-1` if they want a version that is likely or certain to be
up-to-date. 

6.3.5 Notwithstanding 6.3.4, if the server knows that a request is not
idempotent, it MUST set the `expires` value to '-1' (unknown). 
It MAY set `last_updated` to the time at which the request was processed,
or '-1' if the time is irrelevant. 

6.3.6 Final servers MAY use file update times, file sizes, file types, or
direct author guidance to estimate the expiry time.  When no other information
is available, it is RECOMMENDED that the server set the `expires` value to the
time of the request plus 10% of the time since the document was last updated.

6.3.7 Notwithstanding 6.3.6, a server SHOULD determine the expiry time of a
document exactly if it can, rather than using a heuristic. 

6.3.8 If a client makes a request with `last_cached` greater than zero, a final
server SHOULD give a status 70 (unchanged) response if the document was last
updated less recently than the `last_cached` value. Otherwise it MUST return
the document in a status 20 (success) response.

6.3.9 For the avoidance of doubt: if a client makes a request with a
`last_cached` value of '0' or lower, the server MUST return the document if it
can, or an error status if it can not. It MUST NOT return a status 70 (unchanged) 
response.

### 6.4 Caching considerations for end-user clients 

6.4.1 If a client does not cache, it MUST supply '0' as its `last_cached` value
in all requests, except when the user expressly asks for a forced reload.  In
that case it MAY supply '-1'.  A client MUST NOT use `last_cached=-1`
routinely, or in circumstances other than this.

6.4.2 A caching client MUST provide an accessible way for the user to manage the
cache, or to operate without a cache if preferred. 

6.4.3 Except in the circumstance described in 6.4.6 below, if the user makes a
request for a document that was previously cached, and the cached copy is fresh
(i.e., the current time is earlier than the stored expiry time), then the
client MAY return the document to the user without making any request on the
server. For the avoidance of doubt: the client is not compelled to present a
cached document, even if there is one. It is at the client's discretion when,
or whether, to revalidate any cached document.

6.4.4 The client SHOULD offer the user a way to override the behaviour
described in 6.4.3, and thereby make a request on the server, even if the
client has a cached document.  At the client's discretion, or the user's, the
client may make the request as if the cached data were stale (6.4.5), or it may
proceed as if no response had been cached.  In either case the client SHOULD
update its cache in light of the new response. 

6.4.5 If the cached data is stale, the client SHOULD make the request with its
`last_cached` value set to the time the document was cached.  The server MAY
return a 70 (unchanged) response, which MAY contain new `last_updated` and/or
`expires` values. The client SHOULD update its cache with the new values, and 
present the cached document to the user.  However, the server MAY instead return
an updated document. In this case, the client MUST present the new document to
the user, and SHOULD update its cache.

6.4.6 Notwithstanding 6.2.3, a client SHOULD NOT normally present to the user a
cached document where the `expires` value in the response header was '-1'. This
value indicates that the server held the request that delivered to to be not
idempotent. However, a client MAY cache a response like this, to use if the
server later becomes inaccessible. 

6.4.7 A client MUST always make it clear to the user when a document is known
to be unreliable -- for the reason given in 6.4.6 or any other reason. 

6.4.8 If a caching client has no cached response that will satisfy a particular
request, it MUST make the request with `last_cached=0`. If the response
succeeds, the client SHOULD update its cache. If the success response has an
`expires` value that is already stale -- which might happen if the document
came from a proxy -- the client SHOULD warn the user.

6.4.9 At the end user's specific direction, a caching client MAY make a request
with `last_cached=-1`.  The client MUST expect a failure response if the final server cannot be
reached by a proxy. 

## 6.5 Caching considerations for proxies

6.5.1 If a client (which might also be a proxy) makes a request on a proxy with
`last_cached=-1`, the proxy MUST forward the request downstream with the same
`last_cached` value.  If the downstream request fails, the proxy MUST return a
status 43 (proxy error) response, even if it has a cached version of the
requested document, and even if that version is fresh. 

6.5.2 If a client makes a request with `last_cached=0`, the proxy MUST return a
fresh document, except in the circumstances of 6.5.3 below. It MAY return the
document from its cache, if the cached version is fresh. If the proxy has a
stale version in its cache, it MUST forward the request downstream to
revalidate it. 

6.5.3 If the downstream request fails, the proxy MAY return the document from
its cache, whether it is fresh or not. If it does this, the proxy MUST set the
`expires` value in the 20 (success) response to the value it stored when it
cached the document, so the client can tell the document is stale.  
If the request downstream fails and the proxy does not have a copy of the
requested document, it MUST return a status 43 (proxy error) response.

6.5.4 If a client makes a request with `last_cached` greater than zero, 
the proxy MUST either return an updated document if it can, or send a
70 (unchanged) response. 

6.5.5 A proxy MUST NOT send a 70 (unchanged) response unless it either
has the document in its cache and it is fresh, or it forwards the request
downstream and gets a 70 response for the same `last_cached` value.

## 7 Authentication and authorization

### 7.1 General

7.1.1 Kepler's authentication scheme uses TLS client certificates. A server MAY
demand a certificate from the client before granting access to a particular
URI. A server MAY present a different document for the same URI, according to
whether the client has offered a valid certificate, an invalid certificate,
or no certificate at all.

7.1.2 End-user clients SHOULD take reasonable steps to discourage the sending of
client certificates in requests that do not require one. 

7.1.3 Except as detailed in 7.1.4 below, this specification does not mandate
how a Kepler server should carry out authorization, that is, how it should
assign client certificates to protected resources.

7.1.4 The exception to 7.1.3 is that, if access is granted to a particular
URI, it MUST also granted to its parent URIs.

## 8 Internationalization

### 8.1 General 

8.1.1 The Kepler protocol provides a way for a client to signal the user's
language preference, and servers SHOULD endeavour to respect that choice,
where it is practicable.

8.1.2 A client signals its preference using the `language` value in its
request. A client MUST provide this value but, if the user has no preference,
an end-user client may send the value `?` (question mark).

8.1.3 If the user's preference cannot be satisfied, the server MAY send
a response in some other language.

8.1.4 For the avoidance of doubt: a server is not expected to perform
translation of any external content. If an author provides versions of the
content in multiple languages the server MAY select a version according to the
user's preference, but this specification does not mandate such a feature.

8.1.5 A client MUST be willing to accept a response -- either from the server
itself, or from some document it provides -- in a language other than the
user's preference.

8.1.6 The server is NOT required to communicate to the client the language used
in its response and, in fact, this specification provides no mechanism for it
to do so.

8.1.7 Nothing in this section precludes a server from additionally using other
methods to determine a user's language preference.

## 9 Examples

### 9.1 Simple retrieval

Here the client requests a specific document, indicating (with the value "0")
that the server should return the content, regardless when it was last updated.

```
Client: [opens connection]
Client: keplers://example.net/index.md 0 en CRLF
Server: 20 text/markdown 1548 1777745482 CRLF content...
Server: [closes connection]
```

The server responds with the length (1548) and the timestamp of the last
update. The client may cache this response along with the URI and timestamp
for future use.

### 9.2 Permanent failure

```
Client: [opens connection]
Client: keplers://example.net/data 0 fr-FR CRLF
Server: 52 Resource deleted CRLF
Server: [closes connection]
```

The "52" response indicates that the resource once existed at the given
URI, but is no longer available. A "51" response is less final: 
although the request is unlikely to succeed if repeated in the short
term, the resource might plausibly be restored at some point.

### 9.3 Retrieval with cached document

```
Client: [opens connection]
Client: keplers://example.net/index.md 1777745482 en-US,en CRLF
Server: 70 Not changed CRLF
Server: [closes connection]
```

Here the client indicates to the server that it has a cached copy of the
document with a specific timestamp. The server responds that it does not
have a more up-to-date version.

### 9.4 User input 

```
Client: [opens connection]
Client: keplers://example.net/search 0 en CRLF
Server: 10 Please input a search term CRLF
Server: [closes connection]
Client: [prompts user, gets input]
Client: [opens connection]
Client: keplers://example.net/search?gemini%20search%20engines 0 CRLF
Server: 20 text/markdown 1548 -1 CRLF content...
Server: [closes connection]
```

The server responds that the user should enter a search term. The client
prompts the user, then repeats the request with the user's search phrase as the
query. The client supplies '0' for the `last_cached` field, because it doesn't
have a cached response (this will usually be the case with user input). The
server responds with '-1' as the 'updated' field because it generated the
response dynamically, and it knows that the same request may produce a
different response at another time. 

### 9.5 Redirection to change protocol

```
Client: [opens connection]
Client: kepler://example.net/document.html 0 CRLF
Server: 30 keplers://example.net/document.html CRLF
Server: [closes connection]
Client: [opens connection]
Server: keplers://example.net/document.html 0 CRLF
Server: 20 mimetype 12345 1777748765 CRLF content...
Server: [closes connection]
```

The client requests a document using the plaintext `kepler` protocol.  The
server responds that it should try the request for the same resource using the
encrypted `keplers` protocol.

## References

[GEM: The Gemini protocol specification](https://geminiprotocol.net/)

[BCP14: Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/bcp14/)

[RFC2045: Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies](https://www.rfc-editor.org/rfc/rfc2045)

[RFC3987 Internationalized Resource Identifiers (IRIs)](https://www.rfc-editor.org/rfc/rfc3987)

[RFC7231](https://datatracker.ietf.org/doc/html/rfc7231#section-5.3.5)

[STD63: UTF-8, a transformation format of ISO 10646](https://datatracker.ietf.org/doc/rfc3629/)

[STD66: Uniform Resource Identifier (URI): Generic Syntax](https://datatracker.ietf.org/doc/std66/)

[STD68: Augmented BNF for Syntax specifications: ABNF](https://datatracker.ietf.org/doc/std68/)

[STD80: ASCII format for network interchange](https://datatracker.ietf.org/doc/std80/)

[RFC1436: The Internet Gopher Protocol](https://www.rfc-editor.org/rfc/rfc1436)

[RFC7230: Hypertext Transfer Protocol](https://www.rfc-editor.org/rfc/rfc7230)

[RFC8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)

[STD7: Transmission Control Protocol](https://datatracker.ietf.org/doc/std7/)

