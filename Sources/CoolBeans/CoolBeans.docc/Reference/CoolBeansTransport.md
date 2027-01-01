# ``CoolBeans/CoolBeansTransport``

A way for the client to make HTTP requests and read the responses.

## Overview

Return the HTTP status and raw body when you receive a response, including an error response.
Throw when the request can’t complete. Use ``StubTransport`` to exercise both outcomes in a test.
