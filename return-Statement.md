    return <expr>

This evaluates `<expr>` and returns the resulting value from the closest surrounding function. It is not possible to return from within expressions.

The return value does not have to be explicitly specified:

    return

is short for `return nil`.
