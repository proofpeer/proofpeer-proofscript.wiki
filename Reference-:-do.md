Both

    do 
      <block>

and
 
    do*
      <block>

allow to treat a block as a sub block or nested block of the block in which the `do` / `do*` statement appears. A `do`-statement yields the same values as its nested block. A `do*`-statement also yields the same values as its nested block, except when it is used as a [[1-statement|Expressions, Statements & Blocks]], in which case it yields the vector of all yielded values.

A do or do* statement can be used as an expression whenever the extent of the expression is explicitly delimited, for example via surrounding brackets.

 