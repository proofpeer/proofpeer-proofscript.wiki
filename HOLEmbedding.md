* HOL Light embedding

A straightforward embedding of HOL Light in ProofScript has us translate HOL Light
terms, types and theorems to ProofScript terms and theorems in such a way that we can
reproduce the HOL Light inference relation on ProofScript theorems.

** Types

All types are embedded as proofscript terms of type =𝒰=:
  + Type variables are embedded as ProofScript constants.
  + A type constructor of arity n is embedded as a constant of type =𝒰 → 𝒰 → … → 𝒰=
    with =n= antecedents. The type constructor appears in embedded theorems applied
    to =n= embedded type arguments, giving a term of type =𝒰=.

** Terms

All terms are embedded as proofscript terms of type =𝒰=:
  + Free variables are embedded as ProofScript constants.
  + A constant which is polymorphic in =n= variables is embedded as a function of
    type =𝒰 → 𝒰 → … → 𝒰= with =n= antecedents. The constant appears in embedded
    theorems applied to its embedded type arguments.
  + Applications are embedded as applications.
  + Lambda abstractions =λx. f x= are embedded as terms of the form =fun ‹ty› ‹ef›=
    where ty is the embedded type of =x= and =ef= is the embedding of =f=.

HOL Light is a sequent calculus where inference rules are applied to sequents, which
pair a context of assumptions with a theorem. In ProofScript, inference rules are
applied to theorems /inside/ contexts of constants and assumptions. Moreover, in
contrast to HOL Light, contexts cannot be queried for their contents, and so, if such
queries are needed, the content must be shadowed manually.

ProofScript constants representing HOL Light type and term variables must ultimately
be discharged from their contexts, becoming universal quantifiers. In this way, we
can implement HOL Light's =INST= and =INST_TYPE= rules, using ProofScript's
=instantiate= rule, which only specialises quantifiers. Since =INST= and =INST_TYPE=
work across whole sequents (hypothesis and conclusion), this means we also need to
discharge all assumptions before introducing the quantifier.

Similarly, the =ABS= function can potentially eliminate a single term variable from a
HOL Light sequent, binding it in the conclusion by lambda abstraction. This, again,
requires discharging a constant.

Consequently, we cannot generally assume we are in any particular context when
running embedded HOL Light code, since arbitrary constants and assumptions can be
discharged. Instead, we embed all information about a HOL Light sequent in a theorem,
giving it the form:

```
    ∀τ1. (∃x. x ∈ τ1) → ∀τ2. (∃x. x ∈ τ2) → … → ∀τm. (∃x. x ∈ τm)
      → ∀x1. x1 ∈ τ[m+1] → ∀x2. x2 ∈ τ[m+2] → … → ∀xn. xn. xn ∈ τ[m+n]
      → is_true asm1 → is_true asm2 → … → asm[p] → is_true p
```

where =is_true x= is defined as ~x={∅}~.

Each antecedent =(∃x. x ∈ τ)= asserts that the variable =τ= is inhabited. They appear
in ProofScript code with names of the form =ty_inh=. Each antecedent =x ∈ τ= asserts
that the variable =x= belongs to the embedded type =τ=. They appear in code with
names of the form =x_is_ty=.

The inhabitation conditions are used when an inference rule eliminates a term
variable from a sequent and we want to get rid of its now redundant typing condition
=∀x. x ∈ τ → …=.

** Constants

The two primitive types in HOL Light are =bool= and the function space
constructor. These are embedded as:

  + =bool= :: ={∅,{∅}}=
  + =α → β= :: =fnspace ea eb= where ea and eb embed =α= and =β= respectively.

The primitive constant is equality ~= : α → α → bool~, which is embedded as =eq ea=
where =ea= embeds =α=. (TODO: I don't /think/ this needs to be embedded as a function
of the type. It'd be an efficiency gain if we make it untyped).

* Typing

The embedding described above requires that we prove that embedded terms inhabit
their embedded types, in order to perform things like beta reduction, which is
justified by the conditional ProofScript axiom

=∀ X, f, x ∈ X. fun X f x = f x=.

All such typing conditions can be proven from the typing conditions of the type
variables and constants. However, to save having to reprove complex conditions as
terms become complex, we prove them once and then carry around trees of typing
theorems that give a theorem asserting the type of every subterm of a given embedded
term. Thus, in a combination:

=f x ∈ τ=

we also carry around =f ∈ t1= and =x ∈ τ2=, and recursively if =f= and =x= are
combinations. For an abstraction

=(λx. φ x) ∈ fnspace α β=

we additionally carry around the conditional type condition

=∀x. x ∈ α → φ x ∈ β=.

* Embedding implementation

HOL Light terms are represented by ProofScript data structures, and we can embed them
by a recursive traversal. However, we need to introduce the ProofScript constants and
typing assumptions for each HOL Light type variable and term variable. As such, we
first traverse a HOL Light term and build up an appropriate context of constants for
type and term variables. Then, inside this context, we traverse the term a second
time to build the embedded ProofScript term and all typing theorems.

* Coordinating HOL Light variables
When we lift a theorem out of this context, we have a universally quantified and
conditionalised theorem. Functions implementing HOL Light inference rules must
enter a context equivalent to the one from which the variables and conditions were
created. This is easy for one argument inference rules, if we carry around the
context we generated when we embedded the term.

For two argument inference rules, we must somehow combine two such contexts, knowing
in advance which variables were introduced to embed the same HOL Light type or term
variable, so that only one constant is reintroduced in the merged context.

For the abstraction rule, we must go down the list of quantifiers, find the one that
embeds the free variable to abstract over, and then make sure it remains quantified
as all other variables are instantiated. We must also be aware that the abstraction
rule can introduce new type variables into the theorem, and introduce these
accordingly.

For the instantiation rules, we must run down the list of quantifiers, instantiate
the ones to be instantiated, having already introduced new variables if instantiation
introduces them.

When contexts are created afresh, we must also make sure to create new contexts for
the full tree of typing conditions attached to theorems.
