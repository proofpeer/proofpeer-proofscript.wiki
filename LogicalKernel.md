The Logical Kernel
==================

In the tradition of other LCF-style systems like HOL4, HOL-light and Isabelle, ProofPeer has a logical kernel which rests on simply-typed higher-order logic.

Under the assumption that this kernel is bug-free, it guarantees that only sound logical conclusions can be made, because every logical reasoning step needs to pass through the kernel. 

The implementation of the ProofPeer logical kernel can be found in the package [`proofpeer.proofscript.logic`](https://github.com/proofpeer/proofpeer-proofscript/tree/master/src/main/scala/proofpeer/proofscript/logic). 

The functionality of the kernel is described in `Kernel.scala`. This functionality is
divided up among the following main classes and traits:

* `Type`
* `Term`
* `Theorem`
* `Context`
* `Kernel` 

Most of these have corresponding constructs in other HOL kernels; we assume a familiarity with such HOL kernels in the following.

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
* There are three polymorphic constants: *equality*, *universal quantification* and 
  *existential quantification*. These are represented via `PolyConst`, and therefore `PolyConst` also encodes type information. 
  For  example, the term `PolyConst(Kernel.equals, Universe)` represents equality between sets and has type 
  `Fun(Universe, Fun(Universe, Prop))` in all contexts.
* Well-formed terms are always closed, i.e. they have no free variables.

There are two types of names in the logical kernel: `Name` and `IndexedName`:
*  `IndexedName` is just a string, together with an optional index. Indexing names is useful for renaming bound variables. It is also useful because contexts cannot introduce names that have been already introduced earlier; in such a case an index can be chosen that makes the name unique.
*  `Name` is an `IndexedName` together with an optional *namespace*. In general we adopt the convention that names without a namespace are only locally visible, i.e. cannot be accessed from outside the namespace they appear in. A name with a namespace is called a *qualified name*, otherwise it is called an *unqualified name*.

Note that an `IndexedName` is case-sensitive, while a namespace is not (_this is yet to be implemented!!_).
  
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

`Context`
---------
The `Context` type is not found in other HOL-based kernels. It is inspired 
by [Isabelle's contexts](https://link.springer.com/chapter/10.1007%2F978-3-540-85110-3_31). At the same time, it takes over both the job of the `Sequent` data structure usually used in other HOL kernels to represent theorems, and the job of other auxiliary data structures which represent the state of the kernel of other HOL systems like mappings from constants to their types.

The `Context` trait is the largest interface in the kernel, and therefore we present it in a piecemeal fashion. First, every context belongs to a `Kernel` object, and
every context lives in a certain *namespace*, which descends from other parent namespaces:

	trait Context {
  		def kernel : Kernel
  		def namespace : String
  		def parentNamespaces : Set[String]
    
As already mentioned, contexts know which constants have been introduced and what their type is. Terms are well-formed / well-typed only relative to a context:

  		def typeOfConst(const_name : Name) : Option[Type] 
  		def typeOfTerm(term : Term) : Option[Type]

There are four primitive ways of creating a new context from an existing one:

  		def introduce(const_name : Name, ty : Type) : Context
  		def assume(thm_name : Name, assumption : Term) : Theorem
  		def define(const_name : Name, thm_name : Name, tm : Term) : Theorem
  		def choose(const_name : Name, thm_name : Name, thm : Theorem) : Theorem
   
Note that while `assume`, `define`, and `choose` return all theorems instead of contexts, the newly created context can be obtained from the returned theorems.

The primitives `introduce`, `assume`, `define` correspond to Isabelle/Isar's primitives `fix`, `assume` and `def`, respectively. The primitive `choose` expects a theorem
that has the shape of a series of universal quantifications followed by an existential quantification and introduces a skolemized constant for which the theorem (with the existential quantification eliminated) holds. The `choose` primitive is as powerful as the Hilbert choice operator found in other HOL systems.
   
It is possible to store associate theorems with names, and to look them up:   

  		def lookupTheorem(thm_name : Name) : Option[Theorem]
  		def storeTheorem(thm_name : Name, thm : Theorem) : Context
    
There are the usual logical inference rules:  
  
  		def reflexive(a : Term) : Theorem
  		def beta(a : Term) : Theorem 
  		def eta(a : Term) : Theorem
  		def transitive(p : Theorem, q : Theorem) : Theorem
  		def comb(p : Theorem, q : Theorem) : Theorem
  		def modusponens(p : Theorem, q : Theorem) : Theorem 
  		def abs(p : Theorem) : Theorem
  		def equiv(p : Theorem, q : Theorem) : Theorem
  		def instantiate(p : Theorem, insts : List[Option[Term]]) : Theorem

All of the inference rules expect and produce theorems within the current context. In order to transfer theorems betweens contexts, the `lift` method is used:

		def lift(thm : Theorem, preserve_structure : Boolean) : Theorem
	}
    
This transfers `thm` into a theorem of the given context. Note that the shape of the theorem propositon may change due to the transfer, adding hypotheses and quantifications in the process. If `preserve_structure` is `false`, then the resulting theorem will be in [*prenex normal form*](http://en.wikipedia.org/wiki/Prenex_normal_form) (given the input theorem also was).

`Kernel`
--------
Most of the functionality of the ProofPeer logical kernel lies with the `Context` trait. The `Kernel` trait itself therefore just manages namespaces:

	trait Kernel {
  		def completedNamespaces : Set[String]
  		def contextOfNamespace(namespace : String) : Option[Context]
  		def createNewNamespace(namespace : String, parents : Set[String]) : Context
  		def completeNamespace(context : Context) : Context 
	}
    
Implementation
--------------
To obtain an actual `Kernel` object, you use `Kernel.createDefaultKernel()`. The returned kernel implementation is currently not thread-safe. If that turns out to be desirable, it can be easily done, as apart from the `Kernel` object itself the implementations of `Type`, `Term` and `Context` are all immutable. 


