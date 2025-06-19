# Python Package py-vcon-server Version 0.4.1 Released!

We are please to announce the release of py-vcon-server Version 0.4.1.
This release adds a number of improvements to the reliability and test coverage of **py_vcon_server**.

You can get the server version 0.4.1 from pypi using:

    pip3 install py-vcon-server

[py-vcon documentation](../blob/main/py_vcon_server/README.md)

## py_vcon_server Release Notes

### New Features

- **Ability to disable the backgrounded pipeline server**:  
  A new feature has been added that allows users to disable the background pipeline server. This provides more control over server processes and resource usage, enabling customized configurations for different use cases.

### Bug Fixes and Improvements

- **Reliability Improvements in Pipeline Success and Failure Queuing**:  
  Resolved various reliability issues related to the handling of pipeline success and failure queuing. These fixes ensure that the pipeline processing queue is managed more effectively, improving overall stability.

- **Improved Test Coverage**:  
  Test coverage has increased by 5 percentage points, bringing the overall coverage to **85%**. Of the 39 total submodules, **21 have 100% coverage** and **29 have 90% or greater coverage**. Most of the uncovered code is related to diagnostic or rare exception handling cases.

- **Resolved Issues in `in_progress` REST APIs**:  
  Addressed some issues with the `in_progress` REST APIs, improving their error handling when interacting with ongoing jobs and pipelines.

- **Improved Error Handling in Job Queuing**:  
  Enhanced the error case handling in the job queuing process. This improvement helps ensure that failed jobs are better managed, providing more detailed error messages and reducing the risk of failures being overlooked.

- **Improved Error Handling in Server State REST API**:  
  Improved the error handling in the server state REST API. These updates ensure that issues related to server state are properly communicated and handled, preventing disruptions in the pipeline and job processing.

---

These updates contribute to the overall stability, reliability, and efficiency of the **py_vcon_server**, making it easier to manage workflows, handle errors, and integrate with RESTful APIs.