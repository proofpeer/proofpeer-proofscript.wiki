The Logical Kernel
==================

In the tradition of other LCF-style systems like HOL4, HOL-light and Isabelle, ProofPeer has a logical kernel which rests on simply-typed higher-order logic.

Under the assumption that this kernel is bug-free, it guarantees that only sound logical conclusions can be made, because every logical reasoning step needs to pass through the kernel. 

The implementation of the ProofPeer logical kernel can be found in the package [`proofpeer.proofscript.logic`](https://github.com/proofpeer/proofpeer-proofscript/tree/master/src/main/scala/proofpeer/proofscript/logic). 

The functionality of the kernel is described in `Kernel.scala`. This functionality is
divided up among the following classes/traits:

* `Type`
* `Term`
* `Theorem`
* `Context`
* `Kernel` 

Most of these have correspondening constructs in other HOL kernels; we assume a familiarity with such HOL kernels in the following.

`Type`
------
The `Type` datatype is defined through three constructors, `Universe`, `Prop`, and `Fun`:

	sealed abstract class Type
	object Type {
  		case object Universe extends Type
  		case object Prop extends Type
  		case class Fun(domain : Type, range : Type) extends Type
	}

`Universe` is the type of all *Zermelo-Fraenkel sets*, `Prop` the type of *propositions*, and `Fun` the type of *meta-functions* (we call them meta-functions to distinguish them from the functions which are actually sets).

Note two differences to other HOL-kernels: There are no type variables, and there are no custom types. This is because in ProofPeer logical development happens in set theory, and higher-order logic serves us as meta-theory.  

`Term`
------
Our Scala definition for the `Term` datatype is:

	sealed abstract class Term 
	object Term {
  		case class PolyConst(name : Name, alpha : Type) extends Term
  		case class Const(name : Name) extends Term 
  		case class Comb(f : Term, x : Term) extends Term 
  		case class Abs(name : IndexedName, ty : Type, body : Term) extends Term 
  		case class Var(name : IndexedName) extends Term
	}

As usual, we have *constants* (`PolyConst` and `Const`), *variables* (`Var`), *combinations* or applications (`Comb`),
and *abstractions* (`Abs`). 

Unlike types, terms have meaning only relative to a `Context`. Via `context.typeOfTerm(t)` it can be determined if a term `t` is well-formed and which type it has. Note the following:

* Well-formedness really is the same as well-typedness.
* The type of a `Const` is not encoded in the term itself, but rests with the context. This is possible because there  are no type variables, and constants represented via `Const` are monomorphic and have only a single specific type.
* There are four polymorphic constants: *equality*, *implication*, *universal quantification* and 
  *existential quantification*. These are represented via `PolyConst`, and therefore `PolyConst` also encodes type information. 
  For  example, the term `PolyConst(Kernel.equals, Universe)` represents equality between sets and has type 
  `Fun(Universe, Fun(Universe, Prop))` in all contexts.
* Well-formed terms are always closed, i.e. they have no free variables.

There are two types of names: `Name` and `IndexedName`:
*  `IndexedName` is just a string, together with an optional index; indexing names is useful for renaming bound variables etc.
*  `Name` is an `IndexedName` together with an optional *namespace*. In general we adopt the convention that names without a namespace are only locally visible, i.e. cannot be accessed from outside the namespace they appear in.
  

`Theorem`
---------
A `Theorem` is a proposition that has been established as true in a certain context:

	sealed trait Theorem {
  		def context : Context
  		def proposition : Term
	}

Unlike types and terms, theorems cannot be created directly. Theorems can only be created indirectly via a context, and 

	thm.context.typeOfTerm(thm.proposition) == Some(Prop)

will always hold for any theorem `thm`.