The two main facts about theories and namespaces are:

*  Each theory lives in its own unique namespace.
*  Each theory (except `\root`) extends one or more other theories. The collection of all theories forms a tree with `\root` at the top.

Consider the scenario where we have five theories [[A, B, C, D and E|https://github.com/proofpeer/proofpeer-proofscript/tree/master/scripts/examples/namespaces]] such that 

*  B extends A, 
*  C and D extend B,
*  E extends both C and D

This scenario can be depicted like so:

![](https://github.com/proofpeer/proofpeer-proofscript/blob/master/media/Namespaces-Extends.png?raw=true)

 