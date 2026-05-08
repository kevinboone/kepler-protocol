# The Kepler protocol for Internet file transfer

Version 0.1b, May 2026

This document is placed in the public domain under the terms of the
[Creative Commons CC0 1.0 Universal Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).

## What is this?

Kepler is a "small net" protocol derived from the
[Gemini Protocol Specification](https://geminiprotocol.net/). It extends Gemini in 
various ways that are necessary to improve scalability, make servers more accessible
to retro-computing enthusiasts, allow for internationalization, 
and make modest improvements to the user experience.

Kepler is designed to be as easy to implement as Gemini, if Gemini-style
functionality is all that is required. However, Kepler also allows for caching
(including caching proxies) both encrypted and plaintext communication,
language-dependent content generation, and other, minor quality-of-life
improvements.

## What's wrong with Gemini?

Nothing, so long as there continues to be a small, dedicated user base.

Gemini was designed to be an incremental improvement over Gopher, but Gopher
dates from a time before everybody had a computer and broadband Internet
access. The inability to cache transferred files robustly means that Gemini 
will not scale well with increasing numbers of users. It is difficult even to
implement a search crawler, because an index update requires reading every 
file in every Gemini capsule, in full, on every update.

Gemini's insistence on TLS encryption makes it simpler to specify, by
taking away the need to define how encrypted and plaintext components
interact. However, the use of TLS mostly excludes retro-computing
enthusiasts, because TLS is difficult to impossible to implement on
computing devices of the 80s and 90s. This is a shame, because the
kind of people who are interested in retro-computing are largely the same
kind of people who are interested in the "small net". 

Moreover, in a typical Gemini interaction, the TLS handshake generates
the bulk of the network traffic and the computational load. If a document does
not require encryption, it ought to be possible to transfer it
in the clear, creating a further potential improvement in scalability. 

Finally, Gemini, like Gopher, arose in a predominantly English-speaking
world. It use of Unicode makes it possible to support non-English
alphabets, but the protocol still provides no means for the client to tell the
server the user's language preference.

None of these things matter, so long as Gemini continues as a niche technology 
for a small-ish group of technically-minded people. However, in the long term,
they will hinder wider adoption.

## Implementing a Kepler server

Since Kepler is so similar to Gemini, it's trivially easy to modify a Gemini
server like Molly Brown to handle Kepler -- both encrypted and plaintext.  Such
a modification will only allow for heuristic methods of cache control, but
these might be sufficient for simple cases.
["molly-brown-k"](https://github.com/kevinboone/molly-brown-k) is a fork of
Molly Brown that works exactly that way. It only differs from the original in
about thirty lines of code.

There is a live server for plaintext `kepler` here:

[kepler://larsthebear.me/](kepler://larsthebear.me/)

and for TLS-encrypted `keplers` here:

[keplers://larsthebear.me/](keplers://larsthebear.me/)

## Implementing a Kepler client

The [Caztor](https://github.com/kevinboone/caztor) client has rudimentary 
support already. Probably the only visible difference, apart from the obvious
one that the plaintext communication is faster that TLS, is that the client is able to
display a progress indicator when downloading large files. Gemini does not provide
any measure of content length, so even this simple metric cannot be 
displayed.

It is trivially easy to modify an existing Gemini client to support Kepler, 
so long as it does not need to implement any of the actual enhancements that
Kepler provides. Of course doing this, in itself, offers no advantage over
Gemini, except access to Kepler servers.

## Document format support

The Kepler specification deliberately distances itself from the kinds of
documents it might be used with. The Gemini protocol is not, in principle,
bound to the Gemtext document format, but the two have become inseparable.
Kepler does not mandate anything in this regard. Most likely a client would
support Gemini Gemtext, because this is easy to provide. However, the use of
more sophisticated mark-up languages like CommonMark is very much encouraged. 

## Contents of this repository

This repository contains:

* The [Kepler Protocol Specification](kepler_protocol_specification.md);
* A document giving more detail of [how Kepler differs from Gemini](kepler_and_gemini.md);
* Detailed [explanatory notes](explanatory_notes.md), which reference flowcharts
  to illustrate how caching is expected to work
* A list of [unresolved issues and work in progress](todo.md)

## Future plans

It is envisaged that, at some point in the near future, the Kepler Specification
will close, as Gemini has. It is intended to be immutable and nearly impossible
to extend, for the same reasons Gemini is. 

In the meantime, this repository is open for comments and suggestions. Offers of
collaboration are most welcome.

