The ProofScript proof language builds on top of [[the ProofScript programming language]] by adding logic related data types, statement types, and built-in functionality.

The additional data types are *terms*, *types*, *theorems* and *contexts*. These data types correspond 1-1 to the respective concepts appearing in [[the logical kernel]] of ProofScript.

# Terms

Term literals are enclosed between apostrophes `'``'`. The internal syntax of term literals is currently fixed but will later be user-extendable. For examples of the syntax, see theory [[\root|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/root.thy]].

An important feature of term literals is that they can contain *quotes*. Quotes are enclosed between `‹``›` and contain ProofScript expressions (or patterns, if the term literal denotes a [[term pattern|Patterns]]). These expressions must evaluate to either terms, or to strings, and are inserted at the place of the quote into the term literal. Note that while terms are always fully typed and scoped already, strings are not yet, and offer therefore sometimes a more flexible alternative. 

Term literals are always parsed relative to the current context. In fact, all terms are certified relative to a context, usually the one in which they were created.

Equality between terms is modulo alpha/beta/eta-reduction.

# Types

Type literals are written between a leading apostrophe followed by a colon `':` and a final apostrophe `'`, for example `': 𝒰 → ℙ'`. Just as terms, type literals can contain quotes, and they can be used as patterns. Types were introduced as datatype in [[issue #49|https://github.com/proofpeer/proofpeer-proofscript/issues/49]]. Examples for using them can be found in theory 
[[\issues\issue49|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/issues/issue49.thy]].

# Theorems

Theorems are propositions which have been proven relative to a certain context. Theorems are automatically lifted from the context they have been proven in to the context they are used in.

# Contexts

Every ProofScript statement is executed in a given context. The execution of the top-level theory block starts with a context created by merging the contexts associated with the parent theories. 
Executing a statement can either leave the context unchanged or create a new context which is used as context when executing the next statement in the block. The context obtained from executing the last statement of the top-level block is the context that is then associated with the theory. *ProofScript ensures that all theories are conservative extensions of the `\root` theory.*

The context active at the start of the execution of a function is the context which has been active at the site where the function was called.

# Logic Statements

The following lists all logic statements, theory [[examples\LogicStatements|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/LogicStatements.thy]] has examples. Each logic statement can yield a value, which can (except for `context`) optionally be bound to a name via an `<optional-bind>` which has the form `<name>:`. Logic statements can function as [[0-, 1- and *-statements|Expressions, Statements & Blocks]]. When used as 0- or *-statement, logic statements do not yield a value, otherwise they yield the value that would also be bound via the `<optional-bind>`. 

Another syntatic construct that shows up below is `<atomic-expr>`. This denotes atomic expressions, like an expression surrounded by brackets, a literal, or a name. In the situations below, `<atomic-expr>` is always one of the following:

*  A *preterm literal*, this is a term literal which has not been checked yet against a context. This allows it to use names in a preterm literal which have not been introduced yet. 
*  An expression which evaluates to a term.
*  An expression which evaluates to a string, which is then automatically converted into a preterm literal.  

## let

    let <optional-bind> <atomic-expr> 

1.  `<atomic-expr>` evaluates to a preterm literal of the form `<name>` or `<name> : <type>`: then a new context is created which contains a new constant `<name>`; note that `<name>` must be a fresh name. Optionally, the term representing the new constant is yielded.
2.  `<atomic-expr>` evaluates to a preterm literal of the form `<name> = <term>` or `<name> : <type> = <term>`: then a new context is created which contains a new constant `<name>`, where the name again must be fresh. Optionally, a theorem in the new context is yielded with the proposition `<name> = <term>`.

## assume

    assume <optional-bind> <atomic-expr> 

`<atomic-expr>` must evaluate to a term which has type `ℙ`; a new context is created and optionally a theorem in this context is yielded which has this term as proposition.

`assume` cannot be used at the top-level of any theory except `\root`. 

## choose

    choose <optional-bind> <atomic-expr> 
      <block>

`<atomic-expr>` must evaluate to a preterm literal of the shape `<name>` or `<name> : <type>` with a fresh `<name>`. `<block>` is a [[1-block|Expressions, Statements & Blocks]] which must evaluate to a theorem with a proposition of shape

    ∀ x_1 x_2 ... x_n ∃ c. P

`choose` creates then a new context which has a new constant `<name>` and optionally yields the theorem in this new context with proposition 

    ∀ x_1 x_2 ... x_n. P'

 where P' results from P by replacing every occurrence of `c` by `<name> x_1 ... x_n`. 

## theorem

    [theorem] <optional-bind> [<atomic-expr>] 
      <block>

No new context is created.

`<atomic-expr>` must evaluate to a term P of type `ℙ`, or to `nil` or to `nil!`. `<block>` is a [[1-block|Expressions, Statements & Blocks]] which must evaluate to a theorem with proposition P.

If `<atomic-expr>` is not specified or if it evaluates to `nil` or `nil!`, then `<block>` still must evaluate to a theorem. 

If `<atomic-expr>` evaluates to a theorem, then `<block>` must be empty. 

Either the `theorem` keyword or the `<optional-bind>` can be left out; you cannot leave both out but you can then use a simple `:` instead which must be the first character in the line.

If `<atomic-expr>` evaluates to a term, then both canonical and structure preserving lifting are tried out to match the statement of the lifted theorem to the term. If `<atomic-expr>` is not given or evaluates to `nil`, then only canonical lifting is performed, if it evaluates to `nil!`, then only structure preserving lifting is performed. 

## theorem ... by

    [theorem] <optional-bind> <atomic-expr> by <theorems> 

No new context is created.

`<atomic-expr>` must evaluate to a term P of type `ℙ`. `<theorems>` must evaluate to a tuple of theorems, or a single theorem, nil (which means the same as an empty tuple of theorems here), or to a function f. ProofScript then either tries to prove the proposition P with the help of the given theorems and possibly other theorems available in the current context, or applies the function f to the proposition, expecting f to prove it.

Either the `theorem` keyword or the `<optional-bind>` can be left out; you cannot leave both out but you can then use a simple `:` instead which must be the first character in the line.

It is possible to just write `.` instead of `by []`.

## context

    context
      <block>

or
  
    context < <expr> >
      <block>
 
evaluates `<block>` as a [[0-block|Expressions, Statements & Blocks]]. Optionally the context obtained at the end of the block evaluation is yielded. If the optional argument `<expr>` is present, then `<expr>` must evaluate to a context which is then used as the initial context when evaluating `<block>`.

No new context is created.

`context` can directly be used as an expression.

## incontext

    incontext
      <block>

or
  
    incontext < <expr> >
      <block>
 
evaluates `<block>` as either a [[0-block|Expressions, Statements & Blocks]] or a [[1-block|Expressions, Statements & Blocks]], depending on whether a result is needed.  If the optional argument `<expr>` is present, then `<expr>` must evaluate to a context which is then used as the initial context when evaluating `<block>`. 

No new context is created.

Like `context`, `incontext` can directly be used as an expression.

## inliteralcontext

    inliteralcontext
      <block>

or
  
    inliteralcontext < <expr> >
      <block>
 
The block evaluation strategy is identical to that of, for example, an `if`-statement. The difference is that 
the *literal context* during the evaluation of the block will be adjusted. If there is no argument, then the literal context while executing the block will be equal to and evolve with the current context. If there is an argument, then it must evaluate to a context, which will then be fixed to be the literal context during the entire block execution.

Like `if`, `incontext` can directly be used as an expression.

# Logic-related Functionality

All of the functions below belong to the `\root` namespace. Theory [[examples\Logic|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/Logic.thy]] contains examples of their usage.

*  `term t`   
   converts `t` into a term in the current context, where `t` can be a string,
   a term, or a theorem. Note that the proposition of a theorem is lifted into the current context.
*  `fresh x`   
   takes a string x and returns a name which is similar to x (possibly the same) and which has not been used
   for a local constant in the current context yet. ~~There is a short form available for using fresh names in `let` and `choose`: the preterm literal argument to those functions is scanned for quotes of undefined variables. If such a quote `‹x›` is found, then x is automatically bound to `fresh "x"`.~~ 
*  `string t`   
   converts `t` into a string, where `t` can be a string,
   a term, or a theorem. Note that the proposition of a theorem is lifted into the current context.
*  `transitive (eq-1, ..., eq-n)`    
   expects n theorems representing equalities and applies the transitivity rule to all of them in turn
*  `reflexive t`   
   expects a term t and returns a theorem `t = t`
*  `combine (eq-1, ..., eq-n)`   
   expects n theorems `s_i = t_i` and returns the theorem

           s_1 s_2 ... s_n = t1 t2 ... t_n
*  `normalize t`   
   expects a term t and returns a theorem `t = t'` where t' is the beta/eta normal form of t. Note that usually using this function is unnecessary as equality between terms is modulo beta/eta.
*  `modusponens (th-0, th-1, th-2, ..., th-n)`    
   expects n+1 theorems `th-i` such that `th-0` is `p-0` and such that `th-i` for i > 0 is either of the shape 
   `p-i = p-(i+1)` or `p-i → p-(i+1)`. Returns the theorem `p-n`.
*  `equivalence (u, v)`    
   takes theorem u of shape `p → q` and theorem v of shape `q → p`.    
   Returns the theorem `p = q`.
*  `abstract t`   
   takes theorem t of shape `∀ x. u = v` and returns the theorem `(x ↦ u) = (x ↦ v)`.
*  `instantiate (t, x-1, x-2, ..., x-n)`    
   takes theorem t of shape `∀ y-1 y-2 ... y-n. ...` and instantiates the `y-i` with the terms `x-i`. It is possible for `x-i` to be `nil`, in which case the corresponding instantiation is skipped.
* `destcomb t`  
  takes a term t and either returns u and v such that the structure of t is Comb(u, v), 
  where Comb denotes higher-order application of terms, or `nil` if t does not have this structure. 
  Note that `destcomb` operates on the actual structure of the term and may therefore return different   
  results for equal terms.
* `destabs t`  
  If t is not an abstraction then `destabs t` returns `nil`. Otherwise it returns a triple (ctx, x, body),
  where ctx is a context derived from the current context by adding the new constant x, and body
  is the body of the lambda abstraction with x replacing the abstracted over variable.
  Note that `destabs` operates on the actual structure of the term and may therefore return different results for equal terms.
* `lift thm` and `lift (thm, preserve_structure)`  
  Takes a theorem and lifts it into the current context. Usually there is no need to call this function manually, as it gets called whenever the value of a theorem is used. `lift thm` is equivalent to `lift (thm, false)`; `preserve_structure` is `true` if the lifting should be as faithful to the context hierarchy as possible. 
* `literalcontext`
  Returns the current literal context.
  