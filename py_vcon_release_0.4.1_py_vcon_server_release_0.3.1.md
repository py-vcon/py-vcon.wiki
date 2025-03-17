# Joint release of Python packages python-vcon version 0.4.1 and py-vcon-server version 0.3.1!

We are please to announce the new release of the python-vcon and py-vcon-server packages.

[python-vcon documentation](../blob/main/README.md)  
You can get the vcon version 0.4.1 package from pypi using:

    pip3 install python-vcon

[py-vcon-server documentation](../blob/main/py_vcon_server/README.md)  
You can get the server version 0.3.1 from pypi using:

    pip3 install py-vcon-server

# Release Notes

These releases address a number of issues and make necessary changes to support the latest versions for the dependencies: pydantic and FASTapi.  In addition we have updated to support the changes and enable migration from vCon version 0.0.1 to 0.0.2 as defined in the latest IETF Internet-Draft of the [vCon container](https://www.ietf.org/archive/id/draft-ietf-vcon-vcon-container-02.txt)

## Enhancements 
* Use **content_hash** instead of **alg** and **signature** parameters name per vCon version 0.0.2 defined in [draft-vcon-vcon-container-02](https://www.ietf.org/archive/id/draft-ietf-vcon-vcon-container-02.txt)
* New functions to generate and operate on **content_hash** parameter
* Use **mediatype** instead of **mimetype** parameter name per vCon version 0.0.2 defined in [draft-vcon-vcon-container-02](https://www.ietf.org/archive/id/draft-ietf-vcon-vcon-container-02.txt)
* Migrate 0.0.1 version vCon to 0.0.2 version to use **mediatype** and **content_hash** parameters
* Renamed MIMETYPE_* constants to MEDIATYPE_* for consistency
* Added support for pydantic 2.x, with continued support for 1.x
* Added support for FASTapi 0.115.x (latest with pydantic 2.X support)
* Added new Vcon method **set_dialog_parameters**
* Swagger documents now generated using version 3.1.0
* Updated example vCons to version 0.0.2

## Bug Fixes
* Fix defaults on some of the Vcon and Pipeline object models
* Numerous documentation corrections

