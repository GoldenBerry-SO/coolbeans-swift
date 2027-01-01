# ``CoolBeans/AccessDecision``

Whether to unlock the app for this customer.

## Overview

Use ``AccessState/decision`` to decide whether to unlock the app.
Read ``AccessState/reason`` for the explanation. Both a current licence and a licence in its offline grace period can give you ``allow``.

For an optional feature, also check ``AccessState/isEntitled(_:)``.
