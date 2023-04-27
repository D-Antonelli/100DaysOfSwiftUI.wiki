REVIEW NOTES:

🚀 All iPhones have a compact width size class in portrait. In landscape, on the other hand, some have compact width and others regular width.

🚀 The user interface idiom of a device tells us whether the device is a tablet, phone, or TV.

Example

```
extension View {
    @ViewBuilder func phoneOnlyStackNavigationView() -> some View {
        if UIDevice.current.userInterfaceIdiom == .phone {
            self.navigationViewStyle(.stack)
        } else {
            self
        }
    }
}

```

🚀 static let properties are always created lazily. This means they are only initialized when first accessed.

🚀 SwiftUI supports up to three views side by side in a single NavigationView.

🚀 We can force a navigation view to show only one view using `navigationViewStyle()`

Example

```
View.navigationViewStyle(.stack)
```

🚀 If we place views inside a Group the parent view decides how those views should be laid out. This happens because Group is layout neutral.




