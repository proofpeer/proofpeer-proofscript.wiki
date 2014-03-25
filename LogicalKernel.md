The Logical Kernel
==================

In the tradition of other LCF-style systems like HOL4, HOL-light and Isabelle, ProofPeer has a logical kernel which rests on simply-typed higher-order logic.

Under the assumption that this kernel is bug-free, it guarantees that only sound logical conclusions can be made, because every logical reasoning step needs to pass through the kernel. 

The implementation of the ProofPeer logical kernel can be found in the package [`proofpeer.proofscript.logic`](https://github.com/proofpeer/proofpeer-proofscript/tree/master/src/main/scala/proofpeer/proofscript/logic). 

The functionality of the kernel is described in `Kernel.scala`. This functionality is
divided up among the following classes/traits (most of which have clear correspondences in other HOL kernels):

* `Type`
* `Term`
* `Theorem`
* `Context`
* `Kernel` 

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



`Theorem`
---------


