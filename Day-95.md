🍟 Takeaways:

- **Functional vs imperative programming:** While former commands `how` things should happen, latter `what` we want to happen.
- Arrays, Result and Optional few examples where you can apply functional programming with map.
- Transform data with Swift: Map, CompactMap etc..
- **Higher order functions:** Functions that accept a function as a parameter, and returns a function as return value, such as `map()` and `filter()`
- Functional programming with `Result` allows us to use `map` and `mapError`, such as:

```
import Foundation

enum NetworkError: Error {
    case invalidURL
    case requestFailed
}

enum CustomError: Error {
    case genericError
}

func fetchData(from urlString: String) -> Result<Data, NetworkError> {
    guard let url = URL(string: urlString) else {
        return .failure(.invalidURL)
    }

    // Simulate a network request that may fail
    let success = Bool.random()

    if success {
        // Simulate fetching data successfully
        let data = "Fetched data successfully!".data(using: .utf8)!
        return .success(data)
    } else {
        return .failure(.requestFailed)
    }
}

let urlString = "https://example.com/data"
let result = fetchData(from: urlString)

let transformedResult = result
    .map { data in
        // Transform the success value (Data) into a string
        return String(data: data, encoding: .utf8)!
    }
    .mapError { error in
        // Transform the NetworkError into a CustomError
        return CustomError.genericError
    }

switch transformedResult {
case .success(let value):
    print("Success:", value) // value is a String
case .failure(let error):
    print("Failure:", error) // error is of type CustomError
}
```