# Check access on a new Mac

Run a first launch with empty storage and see when to ask for a licence key.

## Add the package

In Xcode, choose File > Add Package Dependencies and enter the package URL.

`https://github.com/GoldenBerry-SO/coolbeans-swift.git`

Add the `CoolBeans` library to your app target. Version 0.1.0 supports macOS 11 and iOS 14 or later.

## Try a first launch

Add this test to a test target that links `CoolBeans`. It creates fresh storage for each run.
The stub records requests locally so you can also check whether the client tried to contact a server.

```swift
import CoolBeans
import XCTest

final class FirstLaunchTests: XCTestCase {
    func testNewDeviceNeedsAKey() async {
        let transport = StubTransport { _, _ in (503, "") }
        let client = CoolBeans(
            configuration: Configuration(product: "photo-editor"),
            storage: InMemoryStorage(),
            transport: transport
        )
        defer { client.stop() }

        let state = await client.open()

        XCTAssertEqual(state.decision, .deny)
        XCTAssertEqual(state.reason, .uninitialized)
        XCTAssertTrue(transport.calls.isEmpty)
    }
}
```

The customer hasn't entered a key and this device has no saved activation.
Show a field where they can enter their key. A message saying their licence expired would be wrong.

## Move to your app

Create one ``CoolBeans/CoolBeans`` client with your product's slug and public keys in ``Configuration``.
Copy the public keys from your Cool Beans console. Keep server secrets out of the app.
Leave out the test storage and transport. On macOS and iOS the defaults use Keychain and URLSession.
If you host your own server, set ``Configuration/baseURL`` when you create the configuration.

On a new device, pass the customer's first key to ``CoolBeans/open(licenseKey:onChange:)``.
After activation the client remembers it, so subsequent launches can call `open()` with no arguments.
Use ``AccessState/decision`` for access and ``AccessState/reason`` to choose the message the customer sees.

- If a customer launches offline with a valid cached licence, keep their work available.
- If the decision allows access and the reason is ``AccessReason/grace``, they can keep working. You can suggest reconnecting.
- If the reason is ``AccessReason/expired``, offer to reconnect and check again. During a trial, the offline token can expire before the trial ends. Keep access locked while the decision is `deny`. Confirm that the licence has ended before suggesting renewal.

The first call returns the current decision. To receive later changes to the decision or reason, pass an `onChange` handler.
Move interface updates to the main actor. With SwiftUI, ``LicenseGate`` does that for you.

Call ``CoolBeans/stop()`` when the app shuts down.
For the online activation above, ``CoolBeans/release()`` needs the saved key and instance ID.
Only confirm that a seat is free when the call returns `true`.
See <doc:ExportButton> for the distinction between changing a plan and replacing a licence.

## See Also

- <doc:ExportButton>
- [Package installation instructions](https://github.com/GoldenBerry-SO/coolbeans-swift#installation)
