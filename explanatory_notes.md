## Explanatory notes for the Kepler specification

This document should be read in conjunction with the specification itself.  It
is not part of the specification, and is not intended to create any obligations
on implementers.

## Notes on section 1 "Connection behaviour and addressing"

1.1.1 The default ports have been chosen to make it possible to run a Kepler
server on a Unix-like system without specific administrative permissions. 

1.2.1 It is important to understand that a TLS handshake might transfer more
data than the request and response combined. This is not the only limitation of
TLS -- see the notes on section 4.1 for more details.

1.2.2 Kepler supports streaming, even though this appears to go against the
general principle outlined in 1.2.3, that the server should close the
connection.  However, the specification says that the server should close the
connection "if it is practicable" and, with an unbounded stream, it will not
be. 

1.2.4 Unlike Gemini, Kepler includes a content-length value in its "success"
response. The client can know how much data to expect in the response and
can, in principle, close its socket after downloading it. Kepler discourages
this behaviour, simply on the grounds of consistency. However, as 1.2.5
points out, a Kepler server can't _prevent_ a client from closing its
connection, and should handle such situations gracefully.

1.2.6 Servers and clients should probably allow their operators to configure
these timeouts, since suitable values are hard to predict.

## Notes on Section 2, "Requests"

2.1.1 The insistence on an absolute URI makes it possible for Kepler servers to
implement virtual hosting. If multiple DNS names map to the same server IP
number, the server always knows the intended virtual host from the URI.

A proxy will also use the absolute URI to route requests. In this case,
however, the authority (hostname) section of the URI might not even map to an
IP in the client's network. The use of the URI for these two purposes is
potentially ambiguous, but unlikely to present a problem in practice. 

2.2.2 The server should respond with status code 59 if it cannot parse
the client's request.

2.3.1 For more on `last_cached`, see the comments for 6.2.2ff. 

2.4.1 For more on `language`, see the comments for section 8. 

## Notes on Section 3, "Responses"

3.1.1 Kepler adds one status code to those of Gemini: 70 (unchanged). This code
is used as part of cache control.

The 'additional information' the specification refers to has a format that depends
on the status code and, in some cases, may be absent altogether.

3.1.4 This provision clarifies that prompts and error messages may use the
full Unicode character set, excluding the control characters.

3.1.7 Unlike Gemini, Kepler stipulates that clients must reject undefined status
codes, as well as codes that are out of range. The Gemini specification says
that servers must not send undefined codes, but that clients should treat them
according to the first digit. This is an inconsistency that Kepler clarifies.

In practice, little harm will be done if clients do not check that status
codes are valid, and simple proceed by testing the first digit, as suggested
in 3.1.5. 

3.1.8 As in all aspects of internationalization (see notes on section 8), a
server is permitted to provide a response in a different language than the
preference supplied in the client's response. However, where it is practicable
to provide language-specific responses, the server should do so. This is
particularly true for text prompts, but the enormity of the task of providing
translations for all the world's languages should not be underestimated. 

3.2.1 The Kepler specification clarifies that the 'prompt' in status-1x
responses is optional.

3.2.3 Clients like search indexers almost certainly _will_ find themselves
receiving status 1x responses, which are meaningless to them, as they
go about their work. 

3.2.4 It is unlikely that the request that gave rise to the 1x response
is cached by the client. That could only happen if the same URI
sometimes produces a 20 "success" response, and sometimes a 1x response.
If a request were that variable in its responses, a properly-designed
server would set the `expires` value in its response to discourage
caching.

3.2.5 This provision is just for URI consistency. In HTTP, sometimes a
"+" is used to encode a space, sometimes "%20".

3.2.6 The specification needs to clarify how to handle the situation described
but, in practice, a server ought not to be using URI query strings as a 
signal that further input is required. 

3.3.1 This section represents one of the largest departures from Gemini.
The response contains items of metadata after the status code, rather than
the single item that Gemini expects. Because a MIME type can including
spaces, it needs to be the last item on the response header, unless
Kepler adopted some other separator than a space.

3.3.2 For certain MIME types, a server could use a '-1' `content_length`
to indicate an unbounded stream, such as an Internet radio broadcast.
This would give clients a strong hint that it would be a mistake
to try to download the entire document. A significant problem with 
Gemini is that there is no way for a client to know when to download
and when to stream.

3.3.3 The server should not rely on the client to close the connection,
because it might not.

3.3.4 Where a final server is returning files from its storage, it should not
be difficult for it to send an accurate value for the `last_updated` time.
Although it is permissible for the server to send '-1' for all responses, this
will be unhelpful to end-user clients.

3.3.5 By 'not idempotent' is meant that the same request may give rise to
a different response on each subsequent request. Clients may not wish to
cache responses of this type.
 
3.3.6 There are a few, well-defined occasions when it is permissible for a
proxy to return a document that is stale -- typically when a downstream server
is unreachable. A client cannot expect always to receive an up-to-date
document, and should check the response metadata to determine how to proceed. 

3.3.9 While the use of compression and/or chunking might improve efficiency
and reliability, at present the additional complexity of implementing
clients and servers seems to outweigh the benefits.

3.3.11 This provision is for the convenience of authors. Although the Kepler
specification does not mandate the handling of any particular document by an
end-user client (3.3.13), it is likely that clients will display some hypertext
documents, such as Gemtext and Markdown.  Different platforms have different
conventions regard end-of-line indicators, and it would not be desirable for an
end-user client to be unable to display text documents created on a different
platform.

3.3.13 An end-user client will almost certainly handle content that is
referenced by simple hypertext documents, such as images in various formats. It
might handle other things, too, but that is at the discretion of the
implementer.

3.4.3 It would be reasonable for a server to redirect all plaintext requests
to TLS requests for the same resource. The converse is probably not true:
end users are unlikely to be happy if their attempts to use TLS are
thwarted by the server. 

3.5.6 The specification says that a client 'should' use the new URI in future.
The reason this is not a 'must' is that it's difficult to implement. The
client would have to maintain a list of all URIs that have been redirected
this way, and intercept user input. Not only is this awkward, it represents
a potential privacy hazard. So, although a client 'should' use the new
URI, it is envisaged that they probably will not. 

3.7.1 See comments on 3.6.1.

3.7.4 In practice, a server is unlikely to know whether a missing resource will
reappear at some point, unless it performs sophisticated content management.
It might instead use status 51 in all cases of missing content.

3.9.1 This is the only response code that Kepler adds to the provision
already present in the Gemini specification.

## Notes on Section 4, "The use of TLS"

4.1.1 User preference is largely for TLS over plaintext these days. If a site
can only host one protocol, it should probably be `keplers`. However, there
are significant advantages to working with plaintext, and it should not
be ruled out.

4.1.2 Because both plaintext and TLS Kepler sites are likely to exist, it would
inconvenient to need different clients for the different protocols.

4.1.3 This provision applies primarily to information that the client will
append to a query string as a result of receiving a 1x (input expected)
response. A user might be quite happy to send the information in the clear, but
ought to be warned first. Ideally, the client would collect information about
which sites the user is happy to send cleartext data to, and then not prompt
again. However, collecting this data is a potential privacy hazard. 

4.2.2 It is not mandatory for clients and servers to try to detect
man-in-the-middle attacks and other kinds of certificate abuse.  It is
recommended, of course, but implementation is awkward, and represents a privacy
hazard, because of the user-specific data that has to be retained.

4.2.4 The purpose of this provision is to clarify that, although a server
should not reject a client's connection attempt on the basis of
the certificate issuer, that does not mean that all certificates are
equal. When deciding which documents or services to allow access to,
a server is permitted to verify the issuer of a certificate which might,
for example, be some institutional CA.

4.3.1 The use of TLS 1.3 is highly recommended, but not mandatory.  At present,
some platforms still do not have the infrastructure to support TLS 1.3.

4.5.1 The use of SNI is mandatory in the Gemini protocol, but Gemini only
supports TLS. Because Kepler allows for plaintext communication, it
can not rely on SNI, because that is a feature of TLS. 

4.5.2 The qualifier that the presence or absence of SNI should not change the
behaviour "except insofar as certificate exchange is concerned" means
that a server _might_ use SNI information to decide which server
certificate to present to the client. If a server responds on multiple hostnames
(in a virtual hosting configuration, for example), and the client verifies the hostname
in the certificate, it will expect to see a certificate hostname that
matches the hostname it used to make the request. It seems reasonable to relax the
"no mandatory SNI" rule to cover this situation, since it will only ever
apply to TLS connections.

4.6.1 It would relieve pressure on a cache if a client or proxy _could_ assume
that `kepler` and `keplers` URIs with the same path denoted the same
resource. Unfortunately, because Kepler allows for redirection from one
protocol to the other, this isn't a safe assumption. 

4.6.2 This is just a consequence of 4.6.1. It is probably not worthwhile
for a client to try to determine whether documents with matching
paths are identical. 

4.7.1 Situations this provision applies to include:

* Links to images referenced from a text document;
* Redirections from `keplers` to `kepler` protocol.

Users who begin an encrypted conversation expect it to remain encrypted.

## Notes on section 5, "Proxies"

Kepler extends the provisions related to proxies well beyond the Gemini
specification. Kepler clarifies not only that proxies
may be implemented and used, but seeks to define how to handle error
situations that only exist when proxies are used. 

5.1.1 Because proxies potential represent a privacy hazard, it's reasonable to
remind the end user when a request is handled by a proxy. However, an end-user
client only knows about the _first_ proxy in the chain and, in that case, the
user will likely have configured it. So this provision appears superfluous.
However, an end-user client may be configured to proxy some requests, and make
others directly, so a reminder is still appropriate.

5.1.2 Mandating support for proxies would make client implementation more
complicated, with only limited benefit. 

5.1.3 This mode of operation is possible because the request URI is absolute.
A server could maintain a list of hostnames it handles internally, and a list
of proxies for other hostnames. 

5.1.4 In practice, a protocol-converting proxy is unlikely to be able to
cache content.

5.3.1 In practice, proxies will almost always need some form of access control.
IP white-listing represents the only relatively robust way to implement this in
Kepler, without complicating the Protocol with proxy-specific authentication
methods, as HTTP does.

## Notes on section 6, "Cache control"

Kepler envisages an "optimistic" form of caching. That is, in order to get the
benefits of caching -- improved responsiveness, reduced load -- we accept the
risk that user might sometimes see an out-of-date document. The greater the
benefits conferred by caching, the larger this risk becomes. 

The Kepler specification relies on servers -- or applications running on
servers -- being able to assess, or estimate, the time at which a document will
expire. That is, the balance between risk and benefit is primarily for a server
to determine.

However, the specification doesn't preclude clients from making their own
assessment of the longevity of a document and, in fact, it encourages the
server to return timestamps that will assist clients in doing this. The
specification does anticipate, however, that if the server says "do not cache
this document", the client will respect that advice. After all, only the server
is in a position to know whether a request is _idempotent_ or not, that is,
whether it might return different data for the same request each time. 

Since Kepler depends on the willingness of a user occasionally to see an
out-of-date document because it is not known to be out-of-date, the
specification also allows that the user might sometimes see a document that
_is_ known to be out of date. This is allowed in situations where the server
can't be contacted, but either the client or a proxy has a stale version in its
cache. Of course, clients should make it clear to end users when this happens,
and should revalidate the stale document at some later time. 

Kepler introduces only three new data elements related to caching: the `last_cached`
value in the request, and the `last_updated` and `expires` values in the
"success" response. With this simplicity, it is impossible to implement
caching schemes of the subtlety that HTTP provides; but Kepler is deliberately
much simpler than HTTP.

6.1.0 The ability of clients and proxies to cache content is the main factor that
distinguishes Kepler from Gemini. Support for caching in end-user clients
and final servers is encouraged, but implementation may be challenging,
which is why implementation is not mandatory.

The costs and benefits of implementing caching _proxies_ have to be weighed up
carefully. Caching is really only practicable -- or, at least, acceptable --
for plaintext requests. As Internet users have become increasingly aware of the
benefits of TLS encryption, the value of caching has diminished. This is true
in the HTTPS world as well -- it is not a specific limitation of Kepler. 

6.2.2 Broadly speaking, a client will set `last_cached` to a positive number
-- a genuine timestamp -- if it has an item in its cache that might 
satisfy the request, but it is stale. The purpose of the request is
to refresh the cached document, that is, to bring it up to date. In 
order to relieve load on the final server, a proxy is allowed to state
that the document is fresh if it has a fresh version in its cache --
it doesn't need to contact the final server. In this way, a proxy
short-cuts the client's route to the final server. 

6.2.3 This section includes a description of the one circumstance in
which a proxy may return a stale document to the client. See the note
on 6.5.3 for more detail.

6.2.4 See the note on 6.5.1 for more detail.

6.3 The [server caching flowchart](img/server_caching_flowchart.png) shows how
a final server might satisfy its obligations under this specification, if
it implements caching. The flowchart does not represent the only 
way a server might do so, and it does not show the handling of error conditions.

6.3.1 See also 6.3.5. The specification does not mandate how `last_updated`
should be used: it may simply be displayed to a user on request. Alternatively,
an end-user client may use this value to make decisions about when to
revalidate cached documents. There should be few circumstances in which
`last_updated` can't be set.

`expires`, on the other hand, may be an estimate and, as 6.3.3ff make clear,
and estimate is better than nothing. Even a poor estimate will allow caching to
serve some purpose. 

However, as 6.3.5 points out, there is at least one circumstance in which it is
necessary for the server to respond with `expires=-1`, and that is that the
server knows the request is likely to get different results on different
occasions. Obviously, any response that has a random element to it will be of
this type, as will some responses that show time variation. 

6.4 The [client caching flowchart](img/client_caching_flowchart.png) shows how an
end user client might satisfy its obligations under this specification, if it
implements caching. The flowchart does not represent the only way to do this,
and it does not show the handling of error conditions.

6.4.1 In order that Kepler be no harder to implement than Gemini, clients
are not required to cache. However, such clients should be implemented
so that they do not disturb the operation of other proxies and servers
that do cache. 

Broadly, a non-caching client sets `last_cached=0` on all requests.
The client may completely ignore the timestamps in the server's
response, or use them to take whatever other action it sees fit.

6.4.2 A caching client might maintain its cache in memory, non-volatile
storage, or some combination of the two. However, because caching is a
potential privacy hazard, end-users need a way to manage the cache, which
might amount to clearing it completely, or clearing items stored in particular
time window. 

Operating without a cache is part of an "incognito" mode of operation, which
all modern web browsers support. Clients might need to modify other modes of
operation to implement an incognito mode, beyond disabling the cache. 

6.4.3 This section describes what ought to be the normal mode of operation for
a client: if the client has a document in its cache, and that document is
fresh, the client should avoid making a request on the server. The ability to
do this is what makes caching effective. However, there is always a risk of
showing the user a stale document, if the freshness of the cached item is not
checked periodically. The client might do this on every request, that is, it
might ask the server whether its cached document is up to date. Unfortunately,
when using TLS, the TLS handshake will often be the most significant cause of
load on the server and the network. Therefore, clients should ideally not
re-validate on every request -- not without express used instructions, anyway.

6.4.4 Because the expiry date of any document, or any other content, is likely to
be an estimate, the user must be offered a way to overrule the 6.4.3 behaviour
on a document-by-document basis.

6.4.5 If the client receives a 70 (unchanged) response, it should
update the "last cached" time held in its cache to match the time it received
the response. It should update the stored expiry time to match the
`expires` value in the response. This will allow the cache to work
properly on subsequent requests for the same document. 

6.4.6 It is at the client's discretion whether to cache responses with a '-1'
`expires` value, or not to. The '-1' value indicates that the document cannot
be relied on to be the same on the next request (or even to exist).  This alone
would suggest that it should not be cached at all.

However, there are circumstances in which the user might prefer to see
a document that is known to be of dubious validity, than to see nothing at all. 
Note that a document with a '-1' expiry _cannot_ ever be "stale", as the
term is used in this specification. Since it doesn't have a meaningful
expiry, it's logically impossible for it to be stale, unless it is taken
to be stale as soon as it is received.

6.4.7 It is at the client's discretion how to handle stale and doubtful
documents, but the end user should certainly be alerted. 

6.4.8 Sending `last_cached=0` allows a caching proxy to return a document,
if it has the document in its cache, and it is fresh. The main purpose
of a caching proxy is to relieve load from final servers, so proxies
must be allowed to return a document if it can. 

6.4.9 Sending `last_cached=-1` tells a proxy that the client does not want a
cached version of the document, but the response must come from the final
server.

6.5 The [proxy caching flowchart](img/proxy_caching_flowchart.png) shows how a
caching proxy might satisfy its obligations under this
specification, if it implements caching. The flowchart does not represent the
only way to do this, and it does not show the handling of error
conditions.

6.5.1 In a "forced reload" situation, the end user expects to see the latest
version of the document, from the final server. Therefore the client's request
must propagate downstream across the whole chain of proxies, until it reaches
the final server. The chain may fail at any point, and the end-client needs to
know that it cannot get the document. Therefore the 43 (proxy error) response
must propagate all the way upstream. 

6.5.2 In practice, the revalidation request described here might propagate
the proxy chain, all the way to the final server. It's plausible that no
proxy has a more up-to-date version of the document than the client. 
After the request has propagated to the final server and been returned,
all proxies will be able to update their caches with a fresh document.

6.5.3 The reason the proxy may return an expired document, in the specific
circumstances of this section, is that the alternative would be to return no document at
all. The client will know the document is stale by expiry time, and may choose
to show it or not, depending on user preference. One of the benefits of
a caching proxy is that provide a service if a final server is unavailable;
the disadvantage of its doing so is that sometimes users will see stale
documents.

6.5.4 If a client makes a request with `last_cached` greater than zero, it
is revalidating its cached document. The client will have set `last_cached` to the 
time at which it stored the document in its cache, and expects the proxy
to either return a fresher version, or to indicate that the document is still
valid, despite not being fresh in the cache.

6.5.5 The situation to be avoided is the proxy validating the client's document
because it has a later version than the client, when its version is
nevertheless stale. 

## Notes on section 7 "Authentication and authorization"

7.1.1 It follows from this provision that that plaintext Kepler provides no
authentication at all, and therefore offers no scheme for authorizing
particular clients for particular resources.

The server responds with status codes 6x to indicate when a certificate
is required.
 
7.1.2 Responses to authenticated requests cannot be cached. Moreover, careless
sending the same certificate to multiple servers is potentially a privacy
hazard as it can, in principle, allow users to be tracked between servers.

7.1.3 Authorization may be all-or-nothing; that is, if a client is granted
access to the server, it has access to every valid URI.  Alternatively, a
server may regulate authorization to the level of individual files, and demand
a different client certificate for each file.

7.1.4 For example, if a certificate provides access to

```
keplers://acme.com/foo/bar
```

it must provides access to

```
keplers://acme.com/foo/
```

so long as `foo` is a valid URI. In all other respects than this, authorization
is at the discretion of the server.

This provision is to make it easier to implement clients and servers.

## Notes on section 8: Internationalization

8.1.2 A client cannot omit the `language` value from the request and still
comply with this specification: doing so would make the request
impossible to parse. However, a client can express no preference by sending
"?". Some users will be concerned that, in principle, providing a language
preference will make a browser easier to fingerprint. So, while the
specification does not mandate anything in this area, it might be advisable
for a client to use "?" as the default, and leave the user to select
as specific language only where necessary.

8.1.3 This specification does not mandate a fall-back language. A server is not
required to respond in English, for example, as a fall-back.

8.1.6 The primary purpose of Kepler is the delivery of hypertext documents
and associated media. It envisages that the reader will be human; people
are generally good at recognizing the languages they understand.

Of course, a client might pass a text document to some translation service,
if the user requests it, and such a service is available.

8.1.7 Another way to determine a user's language preference is to link it to a
client certificate. So long as the same user presents the same certificate on
each interaction, there will be continuity in any stored preferences associated
with a user account. This method, however, is not suitable for plaintext
communication, or any server that does not require authentication. 

