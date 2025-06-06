# Python Package python-vcon (vcon CLI and python library) Version 0.5.0 Released!

We are please to announce the release of py-vcon Version 0.5.0

You can get version 0.5.0 from pypi using:

    pip3 install python-vcon

[py-vcon documentation](../blob/main/README.md)

# Release Notes

## New Features

- **Added support for `filter_plugin` addons**:  
  The `python-vcon` package now supports the ability to install `filter_plugins` separately, even after the `python-vcon` package has already been installed. This provides the flexibility to release `filter_plugins` independently from the core `python-vcon` package. As a result, not all `filter_plugins` need to be bundled with `python-vcon`.  

  An example `filter_plugin` addon, including its build tree, is provided in the repository to help users build their own `filter_plugins`. Whether you want to share them via PyPI or keep them proprietary, the example will help you through the process.

## Event Recap

- **vCon Interop Event (April 23, 2025)**:  
  We held the first `vCon Interop` event, and it was a success! During the event, we identified several ways to make `python-vcon` more robust and tolerant of common vCon edge cases. We resolved all of the issues observed:

## Bug Fixes and Improvements

- **Tolerance for missing encoding parameter in Dialog Objects**:  
  `python-vcon` is now more tolerant of vCons that are missing the encoding parameter in their `Dialog` objects.

- **RFC3338 date format with `z` time offset**:  
  Fixed issues with handling RFC3338 dates that use the `z` time offset.

- **Safer access to object arrays**:  
  Added safer handling when accessing object arrays that may not be present.

- **Support for latest JOSE JWE**:  
  Resolved issues related to supporting the latest JOSE JWE (JSON Web Encryption) specifications.

- **Improved default options for `input_dialogs`**:  
  Made more sensible default value for the `input_dialogs` options for transcriber filter_plugins
