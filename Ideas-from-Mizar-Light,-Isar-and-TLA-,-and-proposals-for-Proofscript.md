# Structured Proof

Isabelle, Mizar, Mizar Light and [Lamport's TLA+](http://research.microsoft.com/en-us/um/people/lamport/pubs/proof.pdf) all support hierarchically structured proofs. The structures come in different types, each of which offers its own semantics for how subproofs are integrated into the theorem to be proven, or how the theorem to be proven is modified for use by subsequent steps.

We consider several types of context/structure-type from TLA+ and Mizar Light:

## Case analysis

Lamport gives the following example of a structured case-analysis from his TLA+ 

```
1. PICK n ∈ S: ...
2. CASE n ≥ 0
3. CASE n < 0
4. QED
Proof: By 1, 2, and 3.
```

In Mizar Light, the proof would be coded as follows:

```
[consider "n:S" st "...";
 per cases
   [[suppose "n >= 0";
     ...
    ]
    [suppose "n < 0";
     ...
    ]]
]
```

Note that Mizar Light is slightly smarter than TLA+, in that the case subproofs do not need to be labelled and then referenced. Mizar Light will use them automatically. If more justification is needed to prove the case-split exhaustive, this can be added after "per cases". It is quite normal, for instance to write `per cases by [<thms>]` or even to write

```
per cases proof
  [<proof that case-splits are exhaustive>]
[[suppose <case 1>
  ...
 ]
 [suppose <case 2>
  ...
 ]
 ...
]
```

### Idea for a Proofscript syntax

```
cases
  case <case 1>
    ...
    <conclusion 1>
  case <case 2>
    ...
    <conclusion 2>
  case <case n>
    ...
    <conclusion n>
  <theorem>
```

where `<theorem>` evaluates to a theorem of the form `<case 1> ∨ <case 2> ∨ ... ∨ <case n>` justifying the case-split.

If each `<conclusion i>` is syntactically equal (up to alpha/beta as usual), then the entire context can evaluate to this shared conclusion. However, it may be desirable to relax this, so that the conclusions merely have to be provably equivalent to each other. We then have to decide which theorem the block evaluates to. We could perhaps choose `<conclusion 1>` by default when an explicit theorem has not been named the goal in an outer `theorem` block.

## Induction

This is premature for now, until we have the machinery in place to define inductive sets within set theory. However, we can at least imagine a simple syntax of the form:

```
induction '∀n. ‹P› n'
  base '‹P› 0'
  step '‹P› n'
    ...
    '‹P› (n + 1)'
```

which might generalise to arbitrary inductive types as

```
induction '∀x. ‹P› x'
  base
    '‹P› a'
  base
    '‹P› b'
  ...
  step '‹P› x ∧ ‹P› y ∧ ... ∧ ‹P› z'
    '‹P› (S x y ... z)'
  step '‹P› x ∧ ‹P› y ∧ ... ∧ ‹P› z'
    '‹P› (T x y ... z)'
  ...
```

## Pick/consider

Lamport's language allows for the following syntax:

```
1. PICK x ∈ S : P(x)
   ...
```

This step introduces a witness `x` for `P`, and is justified provided we can show such an `x` to exist. In Mizar Light, the syntax is similar:

```
consider "x:S" st "P(x)"
  ...
```

Proofscript offers something very close to this in the form of `choose`:

```
choose x
  theorem '∃x. ‹P› x'
```

Do we want something more terse here, where we only need to state the body of the existential?

## Suffices/suffices assume

Lamport and Mizar Light both work under the notion that there is always a goal theorem. In the case of Lamport's TLA, the goal theorems are introduced by every intermediate step. In Mizar Light, as in Isar, they are introduced by an initial "theorem" step, and by the intermediate "have" steps.

Both languages effectively allow this goal to be modified during a proof. For instance, Lamport has a "suffices" keyword. The step `SUFFICES P` is proved by showing that `P` proves the goal theorem, after which the goal becomes `P`. This combines with other primitives. For instance, by using `ASSUME`, the user can write

`SUFFICES ASSUME P PROVES Q`

This step is proved by showing that `P → Q` proves the goal. The step is then referenced as an assumption of `P`, with the goal now becoming `Q`.

For another example, consider

`SUFFICES ASSUME NEW x ∈ S, P(x) PROVES Q`

This step is proved by showing that `∀x ∈ S. P(x) → Q` solves the goal, after which a variable `x` is introduced under the assumption `P(x)` with the goal changed to `Q`.

Mizar Light also has functionality to modify the goal. The keywords `hence` and `thus` both introduce intermediate facts, but will also rewrite the goal with these intermediate facts.

Mizar Light's `assume` step is somewhat like Lamport's `SUFFICES ASSUME`, though the new goal theorem is obtained only implicitly by rewriting with the assumed theorem. We can think of `assume P` step as saying "we may assume P, since otherwise the proof is trivial", even if we need to give some justification for the triviality! Thus, it is not uncommon to write:

`assume "P" from [1;2] by [thm1]`

or even

```
assume "P" proof
  ...
```

much as we have with Lamport's `SUFFICES`. The machinery for this is simple: the justification is only required to show that `¬P` solves the goal.

### Otherwise

Another goal-modifying keyword is available in Mizarlight to support proof-by-contradiction. This keyword can be used as in, for example:

```
otherwise have P
  ...
```

Here, the step is justified by showing that the negation of the goal implies "P", after which the goal becomes ⊥.

## QED

Both Lamport's TLA+ and Mizar light feature a QED step, which must be the final step in a (sub) proof, and which simply expands to the current goal theorem. Its justification is this goal theorem. This saves the user having to retype that goal theorem. In Mizar Light (as in Isar), a keyword "thus" provides similar functionality, allowing the user to state a fact which, in rewriting the goal theorem, will solve it completely, thereby terminating the proof. Both Mizar Light and Isar define "qed" indirectly in terms of a "variable" `thesis` which is available in the proof context to refer to the goal theorem. Mizar Light supports several other variables, namely `opposite` to refer to the negation of `thesis`, and `antecedent` to refer to the left hand side of an implicational goal theorem.

## Types/Set annotations

Notice that TLA+ allows variables to be everywhere introduced as being members of some set, whether by using `NEW` with variables (`let` in Proofscript), or by witnessing existentials using `PICK` (`choose` in Proofscript):

```
NEW x ∈ S
PICK x ∈ S: ...
```

In HOL, this is much the same as providing types with all variables. Without types, do we want to follow Lamport in allowing all variables to be annotated with membership in constructs such as `let` and `choose`?

## Proof by parts

Consider the following

```
(∀x. x ∈ S → x ∈ T) ∧ (∀x. x ∈ T → x ∈ S) → S = T
```

Proofs which use this theorem are often called "element chasing" proofs of equality. Is there a way that such proofs can be written so that, in stating the theorem that S = T, we immediately advertise the proof-technique to use (similar to how we advertise case-analysis, induction and how we use `SUFFICES`) by introducing a custom context that knows how to compose the subproofs together. That is, can we write something like

```
theorem: 'S = T'
  chasing 'x'
    assume 'x ∈ S'
    ...
    qed
  and
    assume 'x ∈ T'
    ...
    qed
```

## Referring to previous anonymous theorems

Mizar Light and Isar allow users to refer to the previous theorem using the variable "this", or indirectly using keywords such as "so" and "hence". Isar has a more general mechanism to gather together a collection of theorems:

```
have <X>
moreover have <Y>
moreover have <Z>
ultimately <W>
```

Here, `<X>`, `<Y>` and `<Z>` are all used as justification for `<W>`, and this is apparent from the proof text without having to introduce names for the intermediate theorems. This is useful when such names are likely to be uninformative, especially when compared to the actual theorems they are bound to. Additionally, Isar allows any previous theorem to be referenced by its literal:

```
have "P ∨ Q"
from `P ∨ Q` have ...
```