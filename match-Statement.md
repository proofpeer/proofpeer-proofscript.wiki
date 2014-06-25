    match <expr>
      case <pattern> => 
        <block>
      case <pattern> =>
        <block>
      ...
      case <pattern> =>
        <block>

After evaluating `<expr>`, its value is matched against the given patterns. The block of the first pattern which matches is evaluated. If no pattern matches, then `match` fails.

A match statement can be used as an expression whenever the extent of the expression is explicitly delimited, for example via surrounding brackets.
