# ``CoolBeans/Configuration``

The product, server address and public keys for your app.

## Overview

Use the product slug from the Cool Beans console. For a self-hosted installation, pass its address as ``baseURL``.
Include the public keys your app needs for offline checks in ``publicKeys``.

Keychain syncing is off by default. If you turn on ``syncsViaICloud``, each device that activates still uses a seat.
