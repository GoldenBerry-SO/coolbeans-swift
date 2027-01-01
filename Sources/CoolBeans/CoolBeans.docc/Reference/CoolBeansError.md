# ``CoolBeans/CoolBeansError``

An error from a licence request or a local check.

## Overview

Use ``code`` to choose the next action. For example, an unknown key can prompt the customer to check the text they entered.
The wording in ``message`` can change. A ``status`` of zero means this error has no associated HTTP status.

For example, the server can accept an activation and the device can then fail to save it.
If you see `storage_failed`, check local storage and the device's activation record before retrying.
The server may already have assigned a seat.
