We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

# Hello World

    theory HelloWorld
    extends \root

    show "Hello World!"

You can run this program in the [[ProofScript batch mode interpreter|Running ProofScript]] by changing to the directory into which you cloned the `proofpeer-proofscript` repository, and issueing

    sbt "run scripts/root.thy scripts/examples/HelloWorld.thy"

This will yield the output (together with additional output from the interpreter):

    ** show (\examples\HelloWorld:4): "Hello World!"

Each ProofScript program / theory belongs to a unique namespace, and this namespace is declared as part of the `theory` header. Also, each theory (except theory `\root`, which has no parent theories) extends one or more  parent theories. 

# Data Types

ProofScript has the following built-in data types: `Nil`, `Boolean`, `Integer`, `String`, `Tuple`, `Set`, `Map` and `Function`. It also has `Contexts`, `Term`, `Type` and `Theorem`, but these are described [[elsewhere|The ProofScript Proof Language]].

The theory [[\examples\DataTypes|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/DataTypes.thy]] provides an overview over what literals and operations are available for the various datatypes.

It is possible to create custom data types, see [[\examples\CustomDatatypes|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/CustomDatatypes.thy]].

# `assert` and `failure`

The sample theories make use of two special statements. The `assert` statement takes an expression and evaluates it. If it evaluates to true, execution continues as normal, if it evaluates to false, execution fails.

    # This is basically a noop
    assert true

    # This will fail execution
    assert false

While `assert` is used both for writing tests and for inserting guards into regular code, 
the `failure` statement is exclusively used for writing tests. It takes a block of statements and executes them.
If any failure occurs, `failure` will succeed and proceed execution as normal. If no failure occurs, `failure` will force execution to fail.

    # This is basically a noop
    failure (x => x) == (x => x)

    # This will fail execution
    failure 1 == 1

There is also a `fail` statement available to explicitly force execution to fail.

    # This will make execution fail
    fail

    # This will also make execution fail while additionally
      providing some information for why the fail happened
    fail "because I can"

# Names

So far we have only computed values, but of course it is also possible to bind those computed values to names. The simplest way to do this is via the `val` statement:

    theory Naming extends \root
    
    val square = x => x * x
    val square_of_7 = square 7
    show square_of_7

Once a name has been introduced, you can rebind it in one of the later statements, like so:

    val n = 0
    show n
    n = 1
    show n
    n = 2
    show n

Note that this rebinding does not mean that "the memory location of n is overwritten". It just means that the name has a new meaning from the rebinding on. In the following, the assertion holds:

    val q = 5
    val times_q = x => q * x
    val u = times_q 7
    q = 6
    val v = times_q 7
    assert 35 == u == v <> q * 7 == 42

Because of the possibility of later rebinding a name, it sometimes makes sense to just declare names:

    val define_later_1 define_later_2

The meaning of this is the same as

    val define_later_1 = nil
    val define_later_2 = nil

You could for example use this style of declaration like that:

    val init
    if v < 10 then
      init = v * 10
    else
      init = v * 12
    show init

[[It is possible to refer to names declared in parent theories|Namespaces]].

# Patterns

The above example features an `if`-statement which is one of the control flow statements available in ProofScript. Another such control flow statement is the `match`-statement:

    val wordOf = x => 
      match x
        case 0 => "none"
        case 1 => "one"
        case 2 => "two"
        case _ => "many"

    assert wordOf 2 == "two" and wordOf 5 == "many" 

In the above, `x` is matched (in that order) against `0`, `1`, `2` and `_`, all of which are *patterns*. The simplest patterns are constant literals, like `1`, `"hello"`, `true`, `nil` or `[1, 2, 3]`. The pattern `_` matches any value. A description of all types of patterns available in ProofScript is available [[on a separate page|Patterns]], and [[there are examples|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Patterns.thy]].

# Type Casts

You can convert values of some data types into values of another data type. The syntax for such type casts is

    <expr> : <TypeDescr>

where `<TypeDescr>` (see [[Type Pattern|Patterns]]) denotes the type that `<expr>` will be converted to (if possible, otherwise execution fails). Obviously a value of type X can always be converted to a value of type X, apart from this trivial case the following conversions are possible:

*  `Integer` to `String`, `Type` to `String`, `Term` to `String`, `Theorem` to `String`,
*  `String` to `Integer`,
*  `String` to `Type`, `Term` to `Type`,
*  `String` to `Term`, `Theorem` to `Term`,
*  `Set` to `Vector`, `Map` to `Vector`,
*  `Set` to `Map`, `Vector` to `Map`,
*  `Vector` to `Set`, `Map` to `Set`.

Note that in patterns or function return types NO SUCH CONVERSION TAKES PLACE. 

# Statements

This is the complete list of proof-unrelated types of statements:

1.  [[any expression can function as a statement|Expressions, Statements & Blocks]]
*  `do` and `do*`   
   [[nested blocks|do and do* Statements]]
*  `if`-`then` and `if`-`then`-`else`   
   [[conditional statements|if Statement]]
*  `match`-`case`   
   [[case distinction|match Statement]]
*  `while`-`do`   
   [[general looping|while Statement]]
*  `for`-`in`-`do`   
   [[iterating through a vector|for Statement]]
*  `val`      
   [[binding names to values|val Statement]]
*  `def`   
   [[defining mutually recursive functions|def Statement]]
*  [[rebinding names to values|Rebinding Names]]
*  `return`   
   [[returning from a function|return Statement]]
*  `show`   
   displaying a value
*  `fail`   
   signal an execution failure
*  `assert`   
   asserting assertions
*  `failure`   
   asserting failure
*  `#`   
   commenting
*  `timeit`
   measuring and displaying execution time

Examples of these statements can be found in [[\examples\Statements|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Statements.thy]].

# Indentation

Whitespace is significant in ProofScript. Lines are separated by CR (code point 13), possibly followed by NL (code point 10), or by NL, possibly followed by CR. The only recognised space character is code point 32. In particular, tabs do not count as whitespace in ProofScript. That means ProofScript rejects theories which contain tab characters.

ProofScript relies on indentation to mark the extent of [[blocks and statements|Expressions, Statements & Blocks]]. For example, all statements of a block must have the same indentation.

A principle in ProofScript is that indentation can only be measured in the number of leading spaces in a line. That means that in

        val x = do*
                  23 + 42
                  17

`23` is indented more than `val` because the only characters in front of `val` and `23` are spaces, and there are more spaces in front of `val` than there are in front of `23`. On the other hand, `23` is not more indented than `x` or `do*`, because there are non-space characters in front of them. There is an exception to this rule:  `42` *is* more indented than `val`, because `42` is certainly more indented than `23` as it is in the same line, and `23` is indented more than `val`.

The above code snippet is therefore invalid: if `23 + 42` and `17` were supposed to make up the nested block of the `do*` statement, then they should be indented relative to `do*`, but as we have just seen, they are not. On the other hand, if they were statements of their own, following the `val` statement, then they must have the same indentation as `val`, but they have not. 

To correct the code one would rewrite it either as

        val x = 
          do*
            23 + 42
            17

or as

        val x = do*
        23 + 42
        17

depending on the intended semantics. A third option is to turn the `do*`-statement into a `do*` expression by surrounding it with brackets:

        val x = (do*
          23 + 42
          17)

This works because for a `do*` *expression* there is no indentation constraint between the `do` keyword and its nested block (while for a `do*` statement the nested block has to be indented more than the `do` keyword).

This indentation principle is useful mostly for two reasons:

*  in a non-fixed-width font, words that have the same number of characters can be of different length,
   therefore giving a misleading impression of indentation if spaces are not the only characters counting as indentation,
*  source code refactorings like replacing a name with a longer or shorter name are stable under the indentation    principle, but could change the semantics of the code because of changing indentation otherwise.








