- Using `Comparable` is favourable over sorting in place because:

- - Is easy to maintain

- - Helps separation of concerns

- Writing data to a documents directory:

- - Pros: 

- - Persistent
- - Can backup with iCloud

- - Cons:
- - In iOS all apps are running on sandbox with hard-guessing names. That means, you can't find directories without API.

- There's no storage limit.
- Only accessible by app.
- Persists as long as app persists in users device.

How to write a file:
- Get url path to directory

- write(to:) method.

- - Parameters:
- - URL to write to (get base url and create a file under it)
- - Whether to make the write atomic, which means write "all at once" -> Other parts of the app would not be able to read data before it's completely written. If you choose otherwise, app would not crash but other parts might read part of data.

- Extending `FileManager` to read from and write to user directory in https://github.com/D-Antonelli/BucketList.
- Learned how to use `completion` handler
