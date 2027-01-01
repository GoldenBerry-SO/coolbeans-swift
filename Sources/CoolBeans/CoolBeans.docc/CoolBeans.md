# ``CoolBeans``

Check a licence on macOS or iOS, decide which features to show and keep the app usable offline.

## Overview

This SDK is for apps you distribute directly.
Start with <doc:FirstLaunch> to see what your app gets back when a customer opens it on a new Mac.
You can run the example without an account or a licence key.

For an app with its own interface, call ``CoolBeans/open(licenseKey:onChange:)`` and use the returned ``AccessState``.
For SwiftUI, keep a ``LicenseGate`` and observe it as the licence changes.

## Topics

### Getting started

- <doc:FirstLaunch>
- <doc:ExportButton>

### Setting up the app

- ``Configuration``
- ``CoolBeans/CoolBeans``
- ``LicenseGate``
- ``LicenseStatus``

### Deciding what to show

- ``AccessState``
- ``AccessDecision``
- ``AccessReason``
- ``EntitlementValue``
- ``OfflineState``

### Working with individual requests

- ``ActivateResult``
- ``InstanceObject``
- ``LicenseObject``
- ``VerifyResult``
- ``CoolBeansError``

### Storing activation details

- ``CoolBeansStorage``
- ``KeychainStorage``
- ``InMemoryStorage``

### Connecting to a server

- ``CoolBeansTransport``
- ``URLSessionTransport``
- ``StubTransport``
