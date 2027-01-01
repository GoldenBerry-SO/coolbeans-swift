# ``CoolBeans/CoolBeans``

A client that activates this device and checks whether the customer can use your app.

## Overview

Keep one client for the lifetime of the app.
Use ``open(licenseKey:onChange:)`` to submit the first key on a new device.
The client can reuse a saved key on later launches.
Call ``stop()`` to end the background checks at shutdown.

For online activation with a saved key and instance ID, use ``release()`` to free the seat when the customer asks.
Only confirm the release after the call succeeds.

For a device set up solely with ``importActivation(_:)``, ask the licence provider to arrange a replacement.
The import does not save a licence key for `release()`.

## Topics

### Checking access

- ``open(licenseKey:onChange:)``
- ``stop()``
- ``release()``

### Inspecting the saved activation

- ``instanceId``
- ``licenseKey``
- ``fingerprint()``

### Working offline

- ``offlineState()``
- ``verifyOffline()``
- ``importActivation(_:)``

### Managing individual requests

- ``activate(licenseKey:name:)``
- ``verify(licenseKey:instanceId:)``
- ``deactivate(licenseKey:instanceId:)``
- ``heartbeat(licenseKey:instanceId:)``
- ``holdSeat()``

## See Also

- <doc:FirstLaunch>
