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

theory \examples\DataTypes extends \root

        # These are the boolean literals:
        show true
        show false

        # These are some integer literals:
        show 42
        show -1

        # These are a few strings,
          some of them contain unicode characters specified
          by their codepoint:
        show "Hello World"
        show "symbol for universal type: \U0001D4B0"
        show "symbol for type of propositions: \U00002119"
        show "again, the symbol for the type of propositions: \u2119"
        show "this namespace: \\examples\\DataTypes"
        show "you can also have \n and \" in a string"

        # This is a vector literal
        show [1, 2, "hello", false]

        # This is a vector literal denoting the same vector
        show (1, 2, "hello", false)

        # This is a single element vector containing 7
        show [7] 

        # and this is just the number 7, not a vector
        show (7)
