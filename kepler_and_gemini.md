# Kepler and Gemini -- similarities and differences

## Overview

Kepler is a lightweight document retrieval protocol with almost exactly the
same syntax and semantics as [Gemini](https://geminiprotocol.net/).  Like
Gemini, the protocol is deliberately inflexible and, once settled, the
specification is intended to be immutable.  

Kepler adds just enough extra metadata to Gemini requests and responses to
enable caching of documents, to provide the client with guidance on the size of
the document to expect from the server, and for the user to express a language
preference. Clients are not _required_ to make use of the additional features;
one that does not can be implemented with exactly the same level of difficulty
as a client for Gemini or Spartan.

Kepler may be encrypted using TLS as Gemini is, but this is not mandatory.

Kepler clients and servers are not compatible with Gemini clients and servers,
but the protocols are so similar that adding `keplers` support to existing
Gemini servers should be trivial. Adding basic support to existing clients
should also be trivial, if no new functionality is to be provided. 

The Kepler protocol is agnostic about the format of documents it transfers.
The response from the server indicates the MIME type, as with Gemini. Clients
can, and probably should, continue to support Gemtext. However, it is envisaged
that clients that make use of Kepler's extended functionality will also be able
to handle more sophisticated formats like Markdown.

## Summary of the differences between the Kepler and Gemini specifications

### Functional differences

- TLS encryption is optional for Kepler, not mandatory as it is for Gemini. The
  specification contains many provisions intended to mitigate the potential security 
  hazards associated with unencrypted operation and, in particular, mixed
  encrypted and plaintext links in the same document.
- Kepler requests carry one additional numeric value, the last-cached time, and
  one textual value, the user language code, that Gemini requests do not.
- Kepler type-20 (success) responses carry three additional numeric values:  a
  content length a last-updated time, and an expiry time.
- Kepler introduces a new response code (70), to indicate that the requested
  resource is unchanged since the client's last-cached time.

### Structural differences 

Besides the additional metadata and response code, there are substantial
differences in how the specifications are written. 

- The Kepler specification contains only requirements, not explanations.  There
  is an "explanatory notes" document, which should be read alongside the
  specification. 
- All the sections of the Kepler specification are numbered, for ease of
  cross-referencing.
- The Kepler specification adds new sections on cache control,
  authentication/authorization, and internationalization.
- The Kepler specification defines terms in more detail than Gemini.

## Minor changes

- Kepler makes no claims about how much code it should take to implement a
  client, but retains the qualitative description "easy to implement".
- Kepler specifies that clients and servers must be willing to accept both
  self-signed and CA-signed certificates. This point is "under discussion" in the 
  Gemini specification.
- The Kepler specification clarifies that a request URI cannot contain
  fragments. The Gemini specification contradicts itself in this area.
- The Kepler specification clarifies that the server should handle a situation
  where the client closes its connection prematurely, even though this may
  not be desirable.

## URL format 

Kepler URLs have a scheme name of 'kepler' for plaintext communication, and
`keplers` for encrypted. Otherwise, they are identical to Gemini URLs, with the
same length restrictions. 

## Default ports

The default port for plaintext `kepler` is 2009 -- the year of launch of the
Kepler Space Telescope. For `keplers` it is 10009. 

## Request line

The request line sent by the client is similar to Gemini, except:

- the URL will have scheme 'kepler' or 'keplers', rather than 'gemini';
- after the URL, the client sends a numeric 'last-cached' time and the user's
  preferred language(s). The time format is seconds after the Unix epoch, and
  the values '0' and '-1' have a specific meaning. If the client does not cache,
  it is reasonable for it to send "0" for this value in all requests. The
  language code is as for HTTP, with the same interpretation. A client can send
  "?" for the language code if it does not wish to specify.

For example;

    kepler://larsthebear.me/ 1777745482 en-US,en\r\n

If the remote resource has not been updated since the last-cached time, the
server sends a 'not-modified' (70) response code, signalling that the
client can safely use its cached copy, and containing a new expiry
time for the document.

The client, however, is not required to maintain a cache and, even if it
does, it is not required to cache any particular document. 

## Responses

Kepler adds one new status code, 70, clarifies the meaning of code 30
(redirection), and modifies the 20 (OK) response.

### 20 response

The header line of the 20 (OK) response for the Gemini protocol is

    20 content-type\r\n

The Kepler protocol modifies this to:

    20 content-length last-updated expires content-type

Clients can't rely on any of these values to be anything other than "-1"
(unknown), although they should be present in all responses. Of course, it is
envisaged that a Kepler server _will_ provide meaningful values unless they are
genuinely unknown (for example, the response is an unbounded data stream), or
the client really should not cache (for example, the response is
non-idempotent).

### 3x response

In addition to the usual redirection responses, a Kepler server may respond
with a redirection from a `kepler` URL to a `keplers` URL, or even a different
kind of protocol (e.g., HTTP) on a different server. It isn't entirely clear in
the Gemini specification exactly what the scope of redirection is.

### 70 response

If the client's request contains a non-zero last-cached time, and this time is
more recent than the server's copy of the resource, the server sends a 70
response. The response will contain a new expiry time.

## Proxies

The Kepler specification sets out in detail how a proxy should work, especially
a caching proxy. It allows that a caching proxy might play a useful role
in maintaining continuity when a server is down, and sets out how a client
should handle receipt of a document whose expiry time is in the past.

## Caching

A significant part of the Kepler specification, and of the explanatory notes, is
dedicated to cache control. The notes reference flowcharts that attempt to
provide a visual representation of the steps involved in handling a cached document,
for end-user clients, proxies, and servers. 

## Use of TLS

Kepler does not mandate that servers support TLS. When TLS is used, it expressly removes Gemini's
mandatory SNI support. SNI cannot play a role in handling Kepler requests,
because it has no equivalent in plaintext communication. The specification
recommends that clients support TLS, because there will be TLS servers.
However, a client that does not support TLS is not non-compliant, opening
the way for the implementation of Kepler clients in retro-computing applications.

## Internationalization

The Kepler specification contains new provisions related to internationalization,
that is, providing documents and other text that depend on the user's 
preferred language. The Gemini specification does make reference in places
to "localization", but does not explain how that is to be implemented.

However, all the internationalization provisions are optional, and the 
specification expressly allows for a server to ignore the user's language
preference if it is impractical to comply. 

## Summary

It is envisaged that modifying an existing Gemini server to support Kepler
protocols will be almost a trivial operation, as the protocols are so similar.
A Kepler server will need to do some additional checks, to determine whether it
needs to respond with a document or a "not changed" status, and it will need to
add a file length and last-updated time to the "20" response.

Modifying a Gemini client to use Kepler will also be trivial -- if the client
does not use the new facilities that Kepler offers. Of course, there's little
purpose to such an approach, and implementing client-side caching could add
significantly to the complexity. However, if a client just wants to be
compatible with Kepler, rather than making full use of it, the necessary
changes are minimal.

