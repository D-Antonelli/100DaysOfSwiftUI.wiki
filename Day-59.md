Link: https://www.hackingwithswift.com/100/swiftui/59

- Takeaways from Core Data review:
1. Core data is available on all of Apple's platforms
2. We can generate code for Core Data entity on XCode, by simply adjusting the Codegen property in the data model inspector
3. We can filter a fetch request using `NSPredicate`. For more complex predicates we can combine multiple instances of `NSPredicate` using `NSCompoundPredicate`
4. `NSPredicate` can have dynamic string values. `%K` placeholder goes for attribute while `%@` goes for value.
5. `NSManagedObject` subclasses automatically conform to the `Hashable` protocol.
6. We can specify single entity inside a fetch request. No multiple entities allowed.
7. It's good practice to check whether a managed object context has any changes before saving.
8. To ensure an attribute is unique, we can use constraints.

- Solved end-of-unit [challenges](https://www.hackingwithswift.com/books/ios-swiftui/core-data-wrap-up) in this [repo](https://github.com/D-Antonelli/CoreDataPlayground)