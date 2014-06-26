The two main facts about theories and namespaces are:

*  Each theory lives in its own unique namespace.
*  Each theory (except `\root`) extends one or more other theories. The collection of all theories forms a tree with `\root` at the top.

## Unqualified Names

Consider the scenario where we have five theories [[A, B, C, D and E|https://github.com/proofpeer/proofpeer-proofscript/tree/master/scripts/examples/namespaces]] such that 

*  B extends A, 
*  C and D extend B,
*  E extends both C and D

This scenario can be depicted like so:

![](https://github.com/proofpeer/proofpeer-proofscript/blob/master/media/Namespaces-Extends.png?raw=true)

It is possible to access the names in parent theories without any namespace qualifier. If a theory has only a single parent theory, then all top-level names of the parent theory can be accessed without any qualifier. That is why in theory B, C and D it is possible to access the unqualified names `x`, `y` and `z`. Theory E on the other hand extends both theory C and theory D and can therefore not access `y` because it is not clear wether `y` is short for `\C\y` or for `\D\y`. Similarly unqualified access to `z` is not possible, because `z` could be short for either `\C\z` or `\A\z`.

## Qualified Names

In the above scenario, theory E can still access `y` and `z` by qualifying them with the appropriate namespace:

    val y = \C\y
    val z = \D\z
    assert y == "C" and z == "A"

A qualified name has the form `<namespace-reference>\<name>`. A namespace reference can be either absolute or relative. Absolute namespace references start with a `\`, relative namespace references don't. 
Namespace reference are made up of components separated by `\`.

Relative namespace references resolve to absolute namespace references:

1.  in `theory <relative-namespace-reference>`, the relative namespace reference is converted into an absolute namespace reference by simply prepending `\`,
*  if the first component of the relative namespace reference is an *alias* (see next section), then the absolute namespace reference is formed by appending the other components to the absolute namespace reference the alias refers to,
*  otherwise the absolute namespace reference is formed by appending the relative namespace reference to the namespace of the directory the current theory belongs to. 

Cases 1 and 3 are illustrated in [[\examples\namespaces\U and \examples\namespaces\V|https://github.com/proofpeer/proofpeer-proofscript/tree/master/scripts/examples/namespaces]].

## Aliases

It is possible to introduce aliases for namespaces. This is the full syntax of the `theory` header:

    theory <namespace-reference>
       <alias-1> = <namespace-reference-1>
       <alias-2> = <namespace-reference-2>
       ...
       <alias-n> = <namespace-reference-n>
    extends
       <namespace-reference>
       <namespace-reference>
       ...
       <namespace-reference>

This header introduces n namespace aliases. Note that for resolving `<namespace-reference-i>`, the previous i-1 aliases `<alias-1>`, ..., `<alias-(i-1)>` are used. For resolving the parent namespace references, all aliases are used, just as in the rest of the theory.

This is illustrated in [[\examples\W|https://github.com/proofpeer/proofpeer-proofscript/tree/master/scripts/examples/namespaces]].

## Logic

The namespace mechanism not only covers names on the programming language level, but also logical names introduced as part of the proof language, for example names introduced via `let`. The namespace mechanism for logical names works identically to the namespace mechanism for program level names, as illustrated 
[[here|https://github.com/proofpeer/proofpeer-proofscript/tree/master/scripts/examples/Lnamespaces]].

There is one minor difference, though. In a logic term, one can refer explicitly to the namespace of the current theory, on the program level this is not possible as the current theory has not finished processing yet and the meaning of its names might still change.






