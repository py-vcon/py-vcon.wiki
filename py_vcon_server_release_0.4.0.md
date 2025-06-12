# Python Package py-vcon-server Version 0.4.0 Released!

We are please to announce the release of py-vcon-server Version 0.4.0.
This release adds significant improvements to the usability and configurability of **py_vcon_server**.
The Visual Pipeline Editor, in particular, provides an intuitive way to build and manage VconPipelines (AI workflows) without the need for coding.
The Visual Pipeline Editor also demonstrates the power of the **Admin RESTful APIs** in **py_vcon_server**.

You can get the server version 0.4.0 from pypi using:

    pip3 install py-vcon-server

[py-vcon documentation](../blob/main/py_vcon_server/README.md)

## New Features

### Visual Pipeline Editor
The **Visual Pipeline Editor** is a new addition to **py_vcon_server**, offering a **true no-code graphical interface** for creating, configuring, deploying, and monitoring VconPipelines.
This feature helps you get up and running quickly with just a few clicks.
The Visual Pipeline Editor also demonstrates the power of the **Admin RESTful APIs** in **py_vcon_server**.

**Key Features:**
- Construct VconPipeline definitions (workflows) with a graphical layout.
- Click to add new VconProcessors to a VconPipeline.
- Click to view and edit VconProcessor options with validation.
- Click to view and edit VconPipeline options with validation.
- Easily add VconPipeline-dependent Queues.
- Navigate to upstream and downstream VconPipelines.
- Streamlined creation and deployment of VconPipelines, Queues, and upstream/downstream VconPipelines.
- Monitor queues, servers, jobs, and settings related to the pipeline.

### Additional Features:
- Configurable number of REST API worker threads.
- Cross-Origin Resource Sharing (CORS) support.
- Support for packaging and installing VconProcessor plugins on top of the py_vcon_server package.
- VconProcessors and VconPipelines (workflows) now include **documentation properties** for annotating and keeping notes on configurations.

## Fixes:
- Fixed issues in the generated documentation for VconProcessors, which were sometimes mixed up.
