    def
      <name-1> <pattern-1> [: <TypeDescr-1>] =
        <block-1>
      <name-2> <pattern-2> [: <TypeDescr-2>] = 
        <block-2>
      ...
      <name-n> <pattern-n> [: <TypeDescr-n>] =
        <block-n>

This defines up to n mutually recursive functions. The `<name-i>` are the names of the functions which are defined. Note that `<name-i>` and `<name-j>` can be equal even if i ≠ j. When one of the functions f is applied to an argument x, the first `<pattern-i>` with f = `name-i` and which matches x is selected;
then `<block-i>` is evaluated and has to yield a single value which is returned as the value of the function application. If no pattern matches the function application fails.

Each case can optionally be annotated with a type description `<TypeDescr>` (see [[Type Patterns|Patterns]]). The return value of a case that carries such an annotation is checked against `<TypeDescr>` and execution fails if the check fails.
