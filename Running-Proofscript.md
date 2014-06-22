Currently there is only one implementation of ProofScript available: a naive interpreter which executes a collection of theory files in batch mode. Here we describe how to set up and use this interpreter.

Setup
-----
Assuming you have [[SBT (Scala Build Tool)|http://www.scala-sbt.org/]] installed, you can compile the interpreter as follows:

    git clone https://github.com/proofpeer/proofpeer-scala.git
    cd proofpeer-scala
    sbt publish-local
    cd ..

    git clone https://github.com/proofpeer/proofpeer-indent.git
    cd proofpeer-indent
    sbt publish-local
    cd ..

    git clone https://github.com/proofpeer/proofpeer-proofscript.git
    cd proofpeer-proofscript
    sbt compile

Executing Scripts
-----------------

To run the interpreter, go to the `proofpeer-proofscript` directory and execute

   sbt "run scripts"
