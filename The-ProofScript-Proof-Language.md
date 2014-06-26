The ProofScript proof language builds on top of [[the ProofScript programming language]] by adding logic related data types, statement types, and built-in functionality.

The additional data types are *terms*, *theorems* and *contexts*. These data types correspond 1-1 to the respective concepts appearing in [[the logical kernel]] of ProofScript.

# Term Literals

Term literals are enclosed between apostrophes `'``'`. The internal syntax of term literals is currently fixed but will later be user-extendable. For examples of the syntax, see theory [[\root|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/root.thy]].

An important feature of term literals is that they can contain *quotes*. Quotes are enclosed between `‹``›` and contain ProofScript expressions (or patterns, if the term literal denotes a [[term pattern|Patterns]]). These expressions must evaluate to either terms, or to strings, and are inserted at the place of the quote into the term literal. Note that while terms are always fully typed and scoped already, strings are not yet, and offer therefore sometimes a more flexible alternative. 

Term literals are always parsed relative to the current context (this might be more problematic than it sounds, see [[issue #17|https://github.com/proofpeer/proofpeer-proofscript/issues/17]]).

# Theorems

# Contexts

# Logic Statements

## assume
## let
## choose
## theorem
## context

# Logic-related Built-in Functionality
