Hello. This repo is for a mbedTLS module for lighttpd 1.4.x that can be used in place or along side of mod_openssl.

Currently (21May17) supported configuration directives:

 mbedtls.engine  - boolean, turn mbedTLS on or off in the current configuration context
 mbedtls.pemfile - path to a file containing the server's certificate and private key in PEM format

Features still to be implemented:
  - client verification
  - delivering a certificate authorithy chain to the client
  - cipher suite selection
  - keep-alive, read ahead
  - TLS protocol version control/restriction
  - renegotiation denial
  - environment population with REMOTE_USER and etc.
  - connection caching
  - SNI
  - putting mtls structs on the heap so config context clones are smaller

Conventions:
  - all configuration commands and outward-facing interfaces prefixed with "mbedtls"
  - all internal APIs prefixed with "mtls"
  - translation unit local static function names end with "_"
  
Untested:
  - CMake build
  - gcc compile
  - Enabling both mod_openssl and mod_mbedtls together, which should be possible
