We will here consider ProofScript as a programming language, without describing the proof language and logic language aspects of ProofScript. These are described [[elsewhere|The Proofscript Proof Language]].

Hello World
-----------

    theory \examples\HelloWorld
    extends \root

    show "Hello World!"

You can run this program in the [[ProofScript batch mode interpreter|Running ProofScript]] by changing to the directory into which you cloned the `proofpeer-proofscript` repository, and issueing

    sbt "run scripts/root.thy scripts/examples/HelloWorld.thy"

This will yield the output (together with additional output from the interpreter):

    ** show (\examples\HelloWorld:4): "Hello World!"

Each ProofScript program / theory belongs to a unique namespace, and this namespace is declared as part of the `theory` header. Also, each theory (except theory `\root`, which has no parent theories) extends one or more  parent theories. 

Data Types
----------
ProofScript has the following data types: *booleans*, *integers*, *strings* and *vectors*. It also has *contexts*, *terms* and *theorems*, but these are described [[elsewhere|The ProofScript Proof Language]].

The theory [[`\examples\DataTypes`|https://github.com/proofpeer/proofpeer-proofscript/blob/master/scripts/examples/DataTypes.thy]] provides an overview over what literals and operations are available for the various datatypes.