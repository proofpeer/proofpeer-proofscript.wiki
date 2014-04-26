# Name Resolution

There are two types of names in the logical kernel: `Name` and `IndexedName`:
*  `IndexedName` is just a string, together with an optional index; indexing names is useful for renaming bound variables etc.
*  `Name` is an `IndexedName` together with an optional *namespace*. In general we adopt the convention that names without a namespace are only locally visible, i.e. cannot be accessed from outside the namespace they appear in.

## Resolving a `Name` relative to a context

