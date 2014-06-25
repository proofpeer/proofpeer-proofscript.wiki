    for <pattern> in <expr> do
      <block>

First `<expr>` is evaluated. If it does not evaluate to a vector, execution fails.
Otherwise each element of the vector from first to last is matched against <pattern>, and for each
successful match, `<block>` is executed.

