*For a better understanding of this page it might be useful to first look at some of the examples provided in
[[\examples\Blocks|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Blocks.thy]].*


The two main elements of ProofScript programs are *blocks* and *expressions*. 

Examples of expressions are `1 + 2`, `1 + 2 == 3`, `(x => x * x) 7`. An expression evaluates to a *value*. 

A block is a (possibly empty) sequence of statements. Each two statements in that sequence must align
on their left hand side, i.e. to their left must only be spaces, and the number of spaces must be the same for both. **Tabs are not recognised as spaces!**

If a statement spans more than one line, then the remaining lines of the statement must be indented at least as much as the first line of the statement. If the statement is an expression statement, the remaining lines must be indented *more*.

For example, the block

    # This is a block
    val x = 10
    x
    x 
     + 1
    x + 2

consists of a comment statement, a `val` statement, and 3 expression statements.

The above block *yields* 3 values, `10`, `11`, and `12`. This is because the `#`-statement does not yield any value, the `val`-statement does not yield a value either, and each of the 3 expression statements yields the value their expression evaluates to. In general, the sequence of values a block yields is just the concatenation of the sequences of values its statements yield. In particular, the empty block yields no values, and a block which consists of only one statement yields exactly the same values as that statement. 

How many values a block / a statement is allowed to yield / must yield depends on the scenario. There are scenarios for each of the following possibilities:

*  0-statement: such a statement must not yield any value
*  0-block : such a block must not yield any value; every statement of the block is a 0-statement
*  1-statement : such a statement must yield exactly one value
*  1-block: such a block must yield exactly one value, which the last statement must yield; in particular, the statements of the block which come before that last statement are 0-statements, and the last statement is a 1-statement
*  *-statement: such a statement can yield an arbitrary number of values
*  *-block: such a block can yield an arbitrary number of values; every statement of the block is a *-statement

The above block can therefore only be a *-block. This means you cannot use it at the top-level of a theory, because the top-level block must be a 0-block. 

Just as the kinds (0, 1, or *) of the statements which form block can be inferred from the kind of the block, the kinds of the nested blocks which appear within statements can be inferred from the type of the statement and the kind of the statement. The following table summarises this relationship for all statements which contain nested blocks. The table relates the type of the statement (row) with the kind of the statement (column) and infers the kind of the nested blocks of the statements:

type of statement    |0     |1     |*
:--------------------|:----:|:----:|:----:
`do`                 |0     |1     |*
`do*`                |0     |*     |* 
`if`                 |0     |1     |*
`match`              |0     |1     |*
`while`              |0     |*     |*
`for`                |0     |*     |*
`val` (bind + rebind)|1     |      |1
`def`                |1     |      |1
`failure`            |*     |      |*
`context`            |0     |0     |0
`incontext`          |0     |1     |1
`inliteralcontext`   |0     |1     |* 
`choose`             |1     |1     |1
`theorem`            |1     |1     |1
`timeit`             |*     |*     |*

Note that where entries are left empty in the above table, the corresponding type/kind combination is not allowed. For example, a `val`-statement will never produce a value, and can therefore not be used as a 1-statement. 

The above table might look complicated but follows naturally from the semantics of the various statements. People who learn ProofScript will usually indirectly learn this through examples without ever being directly confronted with it. 

Certain types of statements can directly be used as expressions whenever their extent is explicitly delimited, for example by surrounding brackets. These types are `do`, `do*`, `if`, `match`, `while`, `for`, `context` and `timeit`. A statement which is used as an expression is always a 1-statement. By utilising either `do` or `do*`, any block can be turned into an expression.
