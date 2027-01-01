# Show an export option in SwiftUI

Enable a 4K export button when the current licence includes that feature.

## Decide whether to enable the button

Imagine a photo editor with standard exports and an optional 4K export.
Someone on the standard plan can use the editor even when the 4K button is unavailable.

Set up a Boolean capability named `export_4k` for the licences that include it.
Give the button the latest ``AccessState``. Until the first check finishes, pass `nil`.

```swift
import CoolBeans
import SwiftUI

struct ExportButton: View {
    let access: AccessState?
    let exportFile: () -> Void

    var canExport: Bool {
        guard let access, access.decision == .allow else { return false }
        return access.isEntitled("export_4k")
    }

    var body: some View {
        Button("Export in 4K") {
            guard canExport else { return }
            exportFile()
        }
        .disabled(!canExport)
    }
}
```

## Refresh after a purchase

A customer adds 4K export to their existing licence while the editor is open.
Both plans allow access, so the app may get the same decision and reason for each.
In version 0.1.0, `onChange` reports a change to the decision or reason.
Changing only a capability won’t trigger that callback.

Keep the latest state in the parent view or its model.
When the customer returns from checkout, call ``CoolBeans/open(licenseKey:onChange:)`` with the saved key
and assign the returned state to that property, even if the decision still says `allow`.
A cached result can still reflect the previous plan, so offer a way to retry when the customer reconnects.

## Try both settings

Use a single test licence. Start with standard export and check that 4K export is disabled.
Enable `export_4k` for that same licence, refresh online and check that the button turns on.
Turn the capability off, refresh again and check that standard export still works.

## Handle a replacement key separately

These steps apply to an online activation with both a saved ``CoolBeans/licenseKey`` and ``CoolBeans/instanceId``.
Ask the customer to confirm that they want to switch licences and release their existing seat.
Stop the old client's background checks with ``CoolBeans/stop()`` and call ``CoolBeans/release()``.
Only submit the replacement key after the release succeeds. If the release fails, keep the old key and offer to retry.
Resume checks for the original licence with `open()` if the customer stays with it.

For a Mac set up solely through ``CoolBeans/importActivation(_:)``, the provider handles the change.
Ask the provider for a replacement activation for this Mac. The import leaves no saved key for `release()`.

## See Also

- <doc:FirstLaunch>
- ``AccessState/isEntitled(_:)``
- ``AccessState/limit(_:)``
