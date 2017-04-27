Hello. Here I am working on an mbedTLS module for lighttpd 1.4.x that can be used in place of mod_openssl.

At this writing I am finishing up coding a "minimum viable module" that just does a basic encrypted connection. Once it gets by my smoke tests I'll put it on the mbedtls-master branch here.

This won't have client verification, re-negotiation thwarting, cipher and encryption level selection and other niceties for a while yet.
