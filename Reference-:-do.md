Both

    do 
      <block>

and
 
    do*
      <block>

allow to treat a block as a sub block or nested block of the block in which the `do` / `do*` statement appears. A `do`-statement yields the same values as its nested block. A `do*`-statement also yields the same values as its nested block, except when it is used as a [[1-statement|Expressions, Statements & Blocks]], in which case it yields the vector of all yielded values.

Surrounding a do or do* statement with brackets `(``)` turns it into an expression.

 