# Python Package python-vcon (vcon CLI and library) Version 0.3.1 Released!

We are please to announce the release of py-vcon Version 0.3.1

You can get version 0.3.1 from pypi using:

    pip3 install python-vcon

[py-vcon documentation](../blob/main/README.md)

# Release Notes

This point release resolves some bugs, adds some robustness and updates for support of new versions of third party APIs.
Many of these changes are in preparation for the [py_vcon_server](../blob/main/py_vcon_server/README.md) which is built upon the python_vcon package and is in the release process right now.

## Bug Fixes

 * Added support for API and behavior changes in third party services and features:
   * OpenAI
   * Deepgram
   * Stable Whisper
    
* Added tenacity and retries to dependent RESTful APIs

* Resolved some issues with SMTP message to vCon conversion
