The two main elements of ProofScript programs are **blocks** and **expressions**. Expressions

There are three main building blocks which make up a ProofScript 

Block are sequences of statements. Each two statements in that sequence must align
on their left hand side, i.e. to their left must only be spaces, and the number of spaces must be the same for both. *Tabs are not recognised as spaces!*

For example, the block

    # This is a block
    val x = 10
    x
    x 
     + 1
    x + 2

consists of a comment statement, a `val` statement, and 3 expression statements. Note that an expression statement can span multiple lines, in this case the additional lines of the expression must all be indented relative to the first line of the expression. 

How many expression statements a block can contain depends on the scenario. There are scenarios for each of the following 3 possibilities:

*  0-block: such a block must not contain any expression statements, and yields therefore no values 
*  1-block: such a block must contain exactly one expression statement, which is then required to be the last statement of the block; a 1-block yields exactly 1 value
*  *-block: such a block can contain any number of expression statements in arbitrary positions; a *-block
  yields an arbitrary number of values

The top-level block of a theory is a 0-block. The kinds of the blocks that appear as part of statements like `if`-`then`-`else` depend on 

*  the kind of the statement
*  how many values that statement is supposed to produce:       
   *  _0_ : a statement that appears in a 0-block, or in a 1-block but is not the last statement of the 1-block, is not allowed to produce any values 
   *  _1_ : a statement that appears in a 1-block and is the last statement of that block must produce exactly 1 
       value; this is also the case if the statement is used as an expression
   *  _*_ : a statement that appears in a *-block is allowed to produce as many values as it wants

The various scenarios play out in a natural way which is illustrated in [[\examples\Blocks|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Blocks.thy]].
