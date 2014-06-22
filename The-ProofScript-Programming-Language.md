We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

Hello World
-----------

    theory \examples\HelloWorld
    extends \root

    show "Hello World!"

This will yield the output (in the current [[batch mode interpreter|Running ProofScript]]):

    ** show (\examples\HelloWorld:4): "Hello World!"

Each ProofScript program / theory belongs to a unique namespace, and this namespace is declared via the `theory` header. Each theory (except theory `\root`) extends one or more  parent theories. Namespaces are case-insensitive. 
