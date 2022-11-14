Link: https://www.hackingwithswift.com/100/swiftui/60

- Reasons why this code is invalid

```
struct ContentView: View {
    var randomText: some View {
        if Bool.random() {
            return Text("Hello, World!")
                .frame(width: 300)
        } else {
            return Text("Hello, World!")
        }
    }

    var body: some View {
        randomText
    }
}
```

- Some detailing about `@ViewBuilder`
- Ways to implement conditional rendering to any kind of property that returns `View`
- Type erasure - what is and trade-offs
- How to resolve decoding conflicts between custom data types and JSON and usage of `.keyDecodingStrategy`. 
- Challenge project: https://github.com/D-Antonelli/FriendFace