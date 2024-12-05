# Python Package python-vcon (vcon CLI and library) Version 0.4.0 Released!

We are please to announce the release of py-vcon Version 0.4.0

You can get version 0.4.0 from pypi using:

    pip3 install python-vcon

[py-vcon documentation](../blob/main/README.md)

# Release Notes

This release has an exciting new set of features and enhancements.

## Enhancements

  * Added support to vCon library for creating vCon Redacted Object and redacted vCons
  * Abstracted UUID handling and accessor for unsigned, signed (JWS) and encrypted (JWE) forms of vCon
  * Added filter_plugin to redact Personal Identifiable Information (PII) in transcript
  * Added filter_plugin to redact a vCon as defined a JQ query
  * Added initial support for vCon Appended and Group Objects
  * vCon sign, verify, encrypt, decrypt are now usable as filter_plugins
  * Allow path objects (file names) for signing and encryptions certs and private keys
  * Added vCon state checking to filter_plugin framework
  * Added option to OpenAI processor to provide response in JSON format
  * Bump the default model for Deepgram transcription
  * Documentation improvements and edits
  * Experimental vCon conversions to/from CBOR format
  * Python 3.11 added to automated Unit testing workflows (now testing Python 3.8-3.11)

## Bug Fixes
  * Corrected a few metadata issues in JWE (signed form of vCon)
  * Fixed CLI support of MP3 files
  * Improved error/exception handling
  * Fixed some package dependency constraints



