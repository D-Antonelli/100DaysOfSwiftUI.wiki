**Some takeaways**

1. SwiftUI uses a three step layout process: 
- - 1. The parent proposes a size
- - 2. The child chooses its own size
- - 3. The parent positions it

2. If we write Text("Hello, World!").background(.red), the text view is a child of the background. Thus, the background view becomes the outermost view, with text inside. (Quoted from HWS)

3. The Color view is layout neutral. This means it asks its child how much space to use, or occupies whatever size the parent suggested.

4. We can align text in a HStack using the baseline of the first or last text views. This is important for creating visual alignment when working with different font sizes.

5. The offset() modifier changes where a view is rendered without actually changing its original dimensions. This subsequent modifiers will use the view's original dimensions.

6. The baseline of text excludes parts of the letter that go below the line, such as "g" or "y".

7. A GeometryReader is given one value inside its layout closure, which is a GeometryProxy containing layout information. We can use this to read our proposed size, our frame, and more.

8. Text views automatically fit the size required to display all their lines. If you want them to be larger you should use padding or a custom frame.

9. The alignmentGuide() modifier lets us write custom code to calculate a view's alignment guide.


up next: challenge https://www.hackingwithswift.com/books/ios-swiftui/layout-and-geometry-wrap-up