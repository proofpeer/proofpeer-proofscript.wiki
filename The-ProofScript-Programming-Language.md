We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

A few simple ProofScript programs
---------------------------------

Here is Hello World in ProofScript:

    theory \examples\HelloWorld
    extends \root

    show "Hello World!"

This will yield the output (in the current [[batch mode interpreter|Running ProofScript]]):

    ** show (\examples\HelloWorld:4): "Hello World!"

