Examples for all types of patterns can be found in the theory [[\examples\Patterns|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Patterns.thy]].

## Constant Literal Pattern

    <literal>

Here `<literal>` can be any constant literal. This pattern matches a value if the value is equal to the value of the constant literal. Examples of constant literals are:

`0`, `12`, `nil`, `nil!`, `true`, `"hello"`, `("h", "e","l","l","o")` 

## Wildcard Pattern

    _

This pattern matches any value.

## Variable Pattern

    <identifier>

This pattern matches any value and binds the value to the specified variable. 

## Vector Pattern

    [<pattern-1>, <pattern-2>, ..., <pattern-n>]

This pattern matches a vector which consists of n elements and where `<pattern-i>` matches the i-th element
of the vector. If n ≠ 1 then the above pattern is equivalent to the pattern

    (<pattern-1>, <pattern-2>, ..., <pattern-n>)

The pattern

    (<pattern>)

matches a value if `<pattern>` matches the value.

## Prepend Pattern

    <pattern-1> <+ <pattern-2>

matches any vector such that `<pattern-1>` matches the first element of the vector and such that `<pattern-2>` matches the rest of the vector.

## Append Pattern

    <pattern-1> +> <pattern-2>

matches any vector such that `<pattern-2>` matches the last element of the vector and such that `<pattern-1>` matches the rest of the vector.

## Conditional Pattern

    <pattern> if <expr>

matches a value if the value matches `<pattern>` and `<expr>` evaluates to `true` in the scope of the pattern match bindings. If `<pattern>` does not match or `<expr>` evaluates to `false`, the conditional pattern does not match.

## Alias Pattern

    <pattern> as <identifier>

matches if the value matches `<pattern>`, and binds `<identifier>` to the value in this case.

## Type Pattern

    <pattern> : <TypeDescr>

matches if the type of the value matches the description given by `<TypeDescr>`, and furthermore `<pattern>` matches the value. Here `<TypeDescr>` can be a primitive type, i.e. either

    Nil
    Boolean
    Integer
    String
    Tuple
    Map
    Set
    Term
    Type
    Theorem
    Context
    Function

or a combination of primitive types, for example `Term | Theorem`. Instead of `X | Nil` the abbreviation `X?` can be used.

## Term Pattern

For information on terms and theorems see [[The ProofScript Proof Language]].

    <term-literal>

A term pattern is a term literal which functions as a pattern. Just as normal term literals, the literal can contain quotes. For term patterns, these quotes are interpreted as patterns. The locations where such quotes can occur are restricted such that the term pattern can be treated as a [[higher-order pattern|http://dx.doi.org/10.1109/LICS.1993.287599]]. Note that [[type inference for term patterns differs from type inference for term literals|Type Inference for ZFH]].  

