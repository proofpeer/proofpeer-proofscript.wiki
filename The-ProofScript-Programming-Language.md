We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

# Hello World

    theory \examples\HelloWorld
    extends \root

    show "Hello World!"

You can run this program in the [[ProofScript batch mode interpreter|Running ProofScript]] by changing to the directory into which you cloned the `proofpeer-proofscript` repository, and issueing

    sbt "run scripts/root.thy scripts/examples/HelloWorld.thy"

This will yield the output (together with additional output from the interpreter):

    ** show (\examples\HelloWorld:4): "Hello World!"

Each ProofScript program / theory belongs to a unique namespace, and this namespace is declared as part of the `theory` header. Also, each theory (except theory `\root`, which has no parent theories) extends one or more  parent theories. 

# Data Types

ProofScript has the following data types: *nil*, *booleans*, *integers*, *strings*, *vectors* and *functions*. It also has *contexts*, *terms* and *theorems*, but these are described [[elsewhere|The ProofScript Proof Language]].

The theory [[\examples\DataTypes|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/DataTypes.thy]] provides an overview over what literals and operations are available for the various datatypes.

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

    theory \examples\Naming extends \root
    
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

# Expressions, Statements & Blocks

The above example features an `if`-statement which is one of the control flow statements available in ProofScript. Here is the complete list of proof-unrelated kinds of statements:

1.  an expression statement
*  `do` and `do*`   
   nested blocks
*  `if`-`then` and `if`-`then`-`else`   
   conditional statements
*  `match`-`case`   
   case distinction
*  `while`-`do`   
   general looping
*  `for`-`in`-`do`   
   iterating through a vector
*  `val`      
   binding names to values
*  rebinding names to values
*  `def`   
   defining mutually recursive functions
*  `show`   
   displaying a value
*  `fail`   
   signal an execution failure
*  `assert`   
   asserting assertions
*  `failure`   
   asserting failure
*  a comment statement
  
Statements are organised in blocks. For two statements to belong to the same block, they must align
on their left hand side, i.e. to their left must only be spaces, and the number of spaces must be the same for both. *Tabs are not recognised as spaces!!*

For example, the block

    # This is a block
    val x = 10
    x
    x + 1
    x + 2

consists of a comment statement, a `val` statement, and 3 expression statements. Note that an expression statement can span multiple lines, in this case the additional lines must all be indented relative to the first line of the expression. 

How many expression statements a block can contain depends on the scenario. There are scenarios for each of the following 3 possibilities:

*  0-block: such a block must not contain any expression statements, and yields therefore no values 
*  1-block: such a block must contain exactly one expression statement, which is then required to be the last statement of the block; a 1-block yields exactly 1 value
*  *-block: such a block can contain any number of expression statements in arbitrary positions; a *-block
  yields an arbitrary number of values

The top-level block of a theory is a 0-block. The kinds of the blocks that appear as part of statements like `if`-`then`-`else` depend on 

*  the kind of the statement
*  how many values that statement is supposed to produce:       
   *  _0_ : a statement that appears in a 0-block, or in a 1-block but is not the last statement of the 1-block, is not allowed to produce any values, 
   *  _1_ : a statement that appears in a 1-block and is the last statement of that block must produce exactly 1 
       value; this is also the case if the statement is used as an expression
   *  _*_ : a statement that appears in a *-block is allowed to produce as many values as it wants,

The various scenarios play out in a natural way which is illustrated in [[\examples\Blocks|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Blocks.thy]].

