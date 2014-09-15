Introduction
------------

The syntax module transforms a string into a `Preterm` which is then transformed via type inference into a `Term` (see [[The Logical Kernel]] for details on `Term` and `Type`).

Our type inference algorithm is based on the usual Hindley-Milner type inference algorithm, but there are complications: 

1. Our syntax does not distinguish between meta-function application and set-function application.
2. For us type inference must result in ground terms, i.e. terms containing no type variables. But Hindley-Milner type inference will compute the most general *polymorphic* typing. 

For example, the expression `∀ x. ∀ y. x y = y` can be typed in infinitely many ways:

* `x` could be a set-function, leading to the typing `x : 𝒰` and `y : 𝒰`.
* If `x` is a meta-function instead, then infinitely many typings are possible:

  * `x : 𝒫 → 𝒫` and `y : 𝒫`
  * `x : 𝒰 → 𝒰` and `y : 𝒰`
  * `x : (𝒰 → 𝒰) → (𝒰 → 𝒰)` and `y : (𝒰 → 𝒰)`
  * `x : (𝒫 → 𝒫) → (𝒫 → 𝒫)` and `y : (𝒫 → 𝒫)`
  * `x : (𝒫 → 𝒰) → (𝒫 → 𝒰)` and `y : (𝒫 → 𝒰)`
  * `x : (𝒰 → 𝒫) → (𝒰 → 𝒫)` and `y : (𝒰 → 𝒫)`
  * ...

  All of these typings could be summarized via the polymorphic typing `x : α → α` and `y : α`.
  
Our type inference algorithm has the following properties, which (as will become apparent) uniquely determine it:

1. Our algorithm will yield a typing if there is a typing at all.
2. Preference is given to the type `𝒰` over all other types. 

In the above scenario, our algorithm will yield the typing `x : 𝒰` and `y : 𝒰`. 

`Preterm` and `Pretype`
----------------------- 

Here is the Scala definition for `Pretype`:

    sealed trait Pretype
    object Pretype {
      case object PTyUniverse extends Pretype
      case object PTyProp extends Pretype
      case class PTyFun(domain : Pretype, range : Pretype) extends Pretype
      case object PTyAny extends Pretype
      case class PTyVar(n : Integer) extends Pretype 
    }

The difference between `Pretype` and `Type` is that `Pretype` has two additional constructors, `PTyAny` and `PTyVar(n)` which represent type variables. Let us call a type *ground* if it contains no occurrences of `PTyAny` or `PTyVar(n)`. Let us further call type B an instance of type A if we can obtain B from A by replacing occurrences of `PTyAny` and `PTyVar(n)` in A simultaneously with arbitrary types, subject only to the condition that if `n` = `m`, we have to replace `PTyVar(n)` and `PTyVar(m)` with the same type. 

And here is the Scala definition for `Preterm`:

    sealed trait Preterm { def typeOf : Pretype }
    object Preterm {
      case class PTmTyping(tm : Preterm, typeOf : Pretype) extends Preterm
      case class PTmName(name : Name, typeOf : Pretype) extends Preterm
      case class PTmAbs(x : IndexedName, ty : Pretype, body : Preterm, body_ty : Pretype) extends Preterm {
        def typeOf = Pretype.PTyFun(ty, body_ty)
      }
      case class PTmComb(f : Preterm, x : Preterm, higherorder : Option[Boolean], typeOf : Pretype) extends Preterm
    }

Unlike `Term`s, `Preterm`s can have type annotations, both explicitly via the `PTmTyping` constructor and implicitly via type parameters of the other constructors. 

The `PTmName` constructor is used to refer to both constants and bound variables, where the name resolution works as follows:
* a qualified name, i.e. a name with a namespace, refers to a constant in the context with the exact same name
* an unqualified name refers to either the innermost bound variable with the same name, or, if no such bound variable exists, to a constant (with a possibly qualified name) in the context. 

Apart from typing annotations and a more relaxed name resolution, the biggest difference between `Preterm`s and `Term`s is that `Preterm` combinations, represented via the `PTmComb` constructor, can correspond to either meta-function application (`higherorder` is `Some(true)` then) or to set-function application (`higherorder` is `Some(false)` then). It is also possible that it is not specified which kind of application is meant (`higherorder` is `None` then).  

We say that a preterm t is ground if all pretypes occurring in it are ground. We say that a preterm s is an instance of a preterm t if we can obtain s from t 
* by replacing occurrences of `PTyAny` and `PTyVar(n)` in t simultaneously with arbitrary types, subject only to the condition that if `n` = `m`, we have to replace `PTyVar(n)` and `PTyVar(m)` with the same type, 
* and by optionally replacing occurrences of `PTmComb(f, x, None, ty)` in t either by `PTmComb(f, x, Some(true), ty)` or by `PTmComb(f, x, Some(false), ty)`.

We define N(t) to be the number of occurrences of `PTmComb(_, _, None, _)` in the preterm t. In particular, when s is an instance of t, then N(s) <= N(t).

G(t): Compute Type Equalities
---------------------------------
For a preterm t to be well-typed, we can compute a system of type-equalities, which we can then solve for a most general polymorphic typing (for how to compute such a solution, see [[Term Rewriting and All That|http://ebooks.cambridge.org/ebook.jsf?bid=CBO9781139172752]], section 4.5: Syntactic Unification). When such a typing exists, let G(t) be the preterm resulting from applying this typing to t, otherwise we say that G(t) has failed. 

The system is computed recursively over the structure of t in a standard fashion. The `PTmComb` case yields different equations depending on the `higherorder` flag:
* `PTmComb(f, x, Some(true), ty)`:     
  The equation `f.typeOf` = `PTyFun(x.typeOf, ty)` is added to the equations resulting from `f` and `x`. 
* `PTmComb(f, x, Some(false), ty)`:     
  The equations `f.typeOf` = `PTyUniverse`, `x.typeOf` = `PTyUniverse` and `ty` = `PTyUniverse` are added to the equations resulting from `f` and `x`.
* `PTmComb(f, x, None, ty)`:     
  No equations are added to the equations resulting from `f` and `x`. 

We call a preterm t well-typed iff all of the equations in the system computed for t are syntactically true.

G(t) has the following properties:

1. If s is well-typed and an instance of t, then G(t) does not fail and s is also an instance of G(t).
2. G(t) is a well-typed instance of t if G(t) does not fail.
3. G(G(t)) = G(t) if G(t) does not fail.
4. N(G(t)) = N(t) if G(t) does not fail.

H(t): Compute `higherorder`
-----------------------------

In certain cases we can replace an occurrence of `PTmComb(f, x, None, ty)` in a preterm
with `PTmComb(f, x, Some(h), ty)`, where `h` is either `true` or `false`:

1. First we check if `cantBeUniv(f.typeOf)` or `cantBeUniv(x.typeOf)` or `cantBeUniv(ty)`:    
   In this case `higherorder` will be set to `Some(true)`.
2. Otherwise we check if `cantBeFun(f.typeOf)`:     
   In this case `higherorder` will be set to `Some(false)`. 

Here `cantBeUniv` and `cantBeFun` are defined as follows:

    def cantBeUniv(ty : Pretype) : Boolean = {
      ty match {
        case PTyProp => true
        case PTyFun(_,_) => true
        case _ => false
      }
    }

    def cantBeFun(ty : Pretype) : Boolean = {
      ty match {
        case PTyUniverse => true
        case PTyProp => true
        case _ => false
      }
    }

Let H(t) be the preterm resulting from making all such possible replacements in the preterm t. It has the following properties:

1. If s is well-typed and an instance of t, then s is also an instance of H(t).
2. H(t) is an instance of t. If t is well-typed, then so is H(t).
3. H(H(t)) = H(t).
4. N(H(t)) <= N(t).
5. N(H(t)) = N(t) implies H(t) = t.
6. If t is ground, then N(H(t)) = 0, i.e. then H(t) has no functional ambiguities.

The Algorithm TypeInfer(t)
--------------------------
Let U(t) be the result of replacing all type variables in the preterm t by `PTyUniverse`.         
We can now describe the type inference algorithm TypeInfer(t) for a given preterm t. We assume that if any application of G fails, then TypeInfer fails as well.

    p := G(H(result from replacing all occurrences of PTyAny in t by fresh PTyVars))
    while(H(p) != p) {
      p := G(H(p))
    }
    q := p
    H(U(q))

This algorithm terminates after at most N(t) iterations. This follows from the fact that if N(G(H(p)) >= N(p) then N(H(p)) >= N(p) which implies H(p) = p.

TypeInfer(t) has the following properties:

1. If there is a well-typed instance s of t, then TypeInfer(t) is a well-typed instance of t.
2. TypeInfer(t) is ground if TypeInfer(t) does not fail.
3. N(TypeInfer(t)) = 0 if TypeInfer(t) does not fail.
4. Let's assume that s is well-typed, ground and an instance of t. Then s can be obtained from TypeInfer(t) by replacing some occurrences of `PTyUniverse` in TypeInfer(t) with other ground types and possibly changing some of the `higherorder` flags in TypeInfer(t).

Let's prove these properties. Properties 2 and 3 are immediate. Next, it is easy to see that if there is a well-typed instance s of t, then q will be a well-typed instance of t and s will be an instance of q. This already proves 4. To prove 1, we need to prove that H(U(q)) is a well-typed instance of q. The only way H(U(q)) can *not* be a well-typed instance of q is that there is an occurrence of `PTmComb(f, x, None, ty)` in q which got converted to `PTmComb(f', x', Some(h), ty')` in H(U(q)) for h either `true` or `false`, producing conflicting type equations. Because of q = H(q) we know:  

* f.typeOf is a `PTyVar`
* x.typeOf is a `PTyVar` or is `PTyUniverse`
* ty is a `PTyVar` or is `PTyUniverse`

This implies that all of f'.typeOf, x'.typeOf and ty' are `PTyUniverse`, which in turn implies that h is `false`. But the type equations added in this case are just f'.typeOf = `PTyUniverse`, x'.typeOf = `PTyUniverse` and ty' = `PTyUniverse`, and therefore cannot possibly produce a conflict. 

Type Inference for Patterns
---------------------------
So far we have been concerned with type inference for terms. ProofScript also allows to do pattern matching on terms. The difference between type inference for terms and type inference for patterns is that while we want monomorphic terms, we want to allow *polymorphic* patterns. This is because some of the type information left out from the pattern specification might be provided by the term which is matched against the pattern. Consider for example the pattern A

    '‹p› = ‹q›'  

or the pattern B

    '∀ x. ‹P› x'

where p, q, and P are the meta variables which become instantiated during matching. If we apply the above type inference for terms to these patterns, then the inferred type for p and q is 𝒰, and for P it is 𝒰 → 𝒫. This means that 

* A would not match '⊥ = ⊥', and 
* B would not match '∀ x. x ∨ ¬x'. 

Therefore we need to modify our type inference algorithm for patterns, so that the above actually matches. 
The final step of TypeInfer(t) is to instantiate all remaining type variables with 𝒰. Instead, we set all undecided higher-order flags to `Some(false)`, leading to the following algorithm TypeInfer'(pattern):

    p := G(H(result from replacing all occurrences of PTyAny in pattern by fresh PTyVars))
    while(H(p) != p) {
      p := G(H(p))
    }
    G(U'(p))

where `U'(p)` is the result of replacing all occurrences of `PTmComb(f, x, None, ty)` in `p`
with `PTmComb(f, x, Some(false), ty)`.

TypeInfer' works well for patterns A and B, inferring the type α for p and q, and the type α → 𝒫 for P, where α is a type variable. These polymorphic types in patterns exist only at an intermediate stage which is not visible to the end user, and therefore do not contradict our strategy of only exposing monomorphic types to the end user.

There are other patterns than A or B for which TypeInfer' still does not behave as we would like. Consider pattern C:

    '∀ x. ‹P› x = ‹Q› x'

TypeInfer'(C) will yield the type 𝒰 for both P and Q instead of the type α → β. This means that C will match the term '∀ x. f x = g x', matching P to 'f : 𝒰' and Q to 'g : 𝒰', but not match the term '∀ x. ⊥ = (x ∨ ¬x)'. Would the type of P and Q instead be inferred as α → β, then P would be successfully matched to 'x ↦ ⊥' and Q to 'x ↦ x ∨ ¬x'. Note that in this case the term '∀ x. f x = g x' would still be successfully matched: P would be 'x ↦ f x', and Q would be 'x ↦ g x'.

The patterns we are considering are from the higher-order pattern fragment discovered by Dale Miller. In these patterns, free variables (i.e. those variables which are about to be matched) must only be applied to distinct bound variables. For improving on TypeInfer', we are going to use this restriction on the shape of patterns by deciding in favour of higher-order function application instead of set-theoretic function application whenever this leads to a more general valid pattern. This results in the algorithm TypeInferPat(pattern):

    p := G(H(result from replacing all occurrences of PTyAny in pattern by fresh PTyVars))
    while(H(p) != p) {
      p := G(H(p))
    }
    G(U'(F(p)))

where F(p) replaces any maximally long occurrence of

    ‹P› ? x1 ? x2 ? x3 ... ? xn

where ‹P› denotes a free variable, ? denotes undecided applications, and all the xi are distinct bound variables, with

    ‹P› ! x1 ! x2 ! x3 ... ! xn

where ! denotes higher-order application.

TypeInferPat works for patterns A, B and C and is the algorithm currently used for pattern type inference. ~~Although it seems likely that in the final step U'(F(p)) can be well-typed if p can, this has not been proven, and is also not assumed in the actual implementation: in case G applied to U'(F(p)) fails, the pattern will simply be declared ill-typed.~~ (see issue #30 : the pattern `(‹rat› : _ → _) ‹rand›` is a counter example).