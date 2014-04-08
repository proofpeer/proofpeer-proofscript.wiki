Hiproofs and Proofscript
========================

Why Hiproofs?
------------- 
* hiproof = proof + compatible hierarchical structure
* hierarchical structure can be chosen to suit the purpose 
  * easier proof inspection by humans
  * more efficient proof object handling by automated tools

Hiproofs in ProofScript
-----------------------
* most low-level hierarchical structure in ProofScript: contexts
* contexts contain information about constants, theorems, syntax
* contexts (usually) have a parent context
* built-in contexts: `assume`, `introduce`, ...
* planned: user-definable contexts (`induct`, `cases`, ...)
* hiproofs and contexts seem to be closely related
* various possible ways to exploit this relationship:
  * for proofscript visualisation
  * for proof object generation by automated tools
  * ... ? 
