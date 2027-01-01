# ``CoolBeans/VerifyResult``

The response to an individual online licence check.

## Overview

A request can fail to reach the server. In that case, ``valid`` alone cannot tell you whether the customer has access.

For app startup, prefer ``CoolBeans/open(licenseKey:onChange:)``. It checks the saved licence when an online answer is inconclusive.
