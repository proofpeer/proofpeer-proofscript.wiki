Hiproofs and Proofscript
========================

Why Hiproofs? 
* hiproof = proof + compatible hierarchical structure
* hierarchical structure can be chosen to suit the purpose 
  * easier proof inspection by humans
  * more efficient proof object handling by automated tools

Hiproofs in ProofScript
* most low-level hierarchical structure in ProofScript: Contexts
* Contexts contain information about constants, theorems, syntax
* Contexts (usually) have a parent context
* Built-in contexts: `assume`, `introduce`, ...
* Planned: user-definable contexts
*  
