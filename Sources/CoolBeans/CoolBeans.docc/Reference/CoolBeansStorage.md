# ``CoolBeans/CoolBeansStorage``

A store for the device identifier and saved licence details.

## Overview

Use ``KeychainStorage`` on Apple platforms and ``InMemoryStorage`` in tests.
If you provide your own implementation, keep the values across launches and synchronise concurrent reads and writes.
Return `false` from ``set(_:_:)`` if you can’t save a value.
