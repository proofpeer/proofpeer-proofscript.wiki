We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

Hello World
-----------

    theory \examples\HelloWorld
    extends \root

    show "Hello World!"

This proof script will yield the output (in the current [[batch mode interpreter|Running ProofScript]]):

    ** show (\examples\HelloWorld:4): "Hello World!"

Each ProofScript program / theory belongs to a unique namespace, and this namespace is declared as part of the `theory` header. Also, each theory (except theory `\root`, which has no parent theories) extends one or more  parent theories. Namespaces are case-insensitive. 

Data Types
----------
ProofScript has the following data types: *booleans*, *integers*, *strings* and *vectors*. It also has *contexts*, *terms* and *theorems*, but these are described [[elsewhere|The ProofScript Proof Language]].
