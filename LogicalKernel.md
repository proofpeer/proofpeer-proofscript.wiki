The Logical Kernel
==================

In the tradition of other LCF-style systems like HOL4, HOL-light and Isabelle, ProofPeer has a logical kernel.
Under the assumption that this kernel is bug-free, it guarantees that only sound logical conclusions can be made, because every logical reasoning step is made only through the kernel. 

The implementation of the ProofPeer logical kernel can be found in the package [`proofpeer.proofscript.logic`](https://github.com/proofpeer/proofpeer-proofscript/tree/master/src/main/scala/proofpeer/proofscript/logic). 

The functionality of the kernel is described in `Kernel.scala`, through