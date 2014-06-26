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

It is possible to access the names in parent theories without any namespace qualifier. If a theory has only a single parent theory, then all top-level names of the parent theory can be access without any qualifier. That is why in theory B, C and D it is possible to access the unqualified names `x`, `y` and `z`. Theory E on the other hand extends both theory C and theory D and can therefore not access `y` because it is not clear wether `y` is short for `\C\y` or for `\D\y`. Similarly unqualified access to `z` is not possible, because `z` could be short for either `\C\z` or `\A\z`.

## Qualified Names

In the above scenario, theory E can still access `y` and `z` by qualifying them with the appropriate namespace:

    val y = \C\y
    val z = \D\z
    assert y == "C" and z == "A"



