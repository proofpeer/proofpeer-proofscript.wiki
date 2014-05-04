# Name Resolution

There are two types of names in the logical kernel: `Name` and `IndexedName`:
*  `IndexedName` is just a string, together with an optional index. Indexing names is useful for renaming bound variables. It is also useful because contexts cannot introduce names that have been already introduced earlier; in such a case an index can be chosen that makes the name unique.
*  `Name` is an `IndexedName` together with an optional *namespace*. In general we adopt the convention that names without a namespace are only locally visible, i.e. cannot be accessed from outside the namespace they appear in. A name with a namespace is called a *qualified name*, otherwise it is called an *unqualified name*.

Note that an `IndexedName` is case-sensitive, while a namespace is not (_this is yet to be implemented!!_).

## Resolving a `Name` relative to a context

Names of type `Name` are used both for theorems and for constants. Each context has two maps from names to theorems and constants, respectively. These maps are accumulative in the sense that they also contain all mappings arising from parent contexts.

Now let N be the `Name` to be resolved (either as a theorem or as a constant) relative to the context C. This is the resolution process:

...

 

