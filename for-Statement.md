    for <pattern> in <expr> do
      <block>

First `<expr>` is evaluated. If it does not evaluate to a vector, execution fails.
Otherwise each element of the vector from first to last is matched against <pattern>, and for each
successful match, `<block>` is executed.

A for statement can be used as an expression whenever the extent of the expression is explicitly delimited, for example via surrounding brackets.

