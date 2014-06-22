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

This tells the interpreter to search through the `proofpeer-proofscript/scripts` directory and treat all .thy files it finds there or in one of its subdirectories as a ProofScript theory. Note that there is no relation enforced between the name or location of a theory file and its content.

You can give multiple directories / files as arguments to the interpreter, for example:

    sbt "run scripts /Users/stevenobua/test.thy"

The one thing you have to ensure is that `scripts/root.thy` is always among the theory files you are executing. 

The order of execution of all theory files is given by a topological sorting based on theory dependencies. If the execution of a theory fails, none of the dependent theories are executed.

Editing Scripts
---------------
There is no good editing solution yet for editing ProofScripts, here is a workaround until something becomes available: 

*  do `git clone https://github.com/proofpeer/proofpeer-scripteditor.git` to get the editor component of ProofPeer
*  open the page `proofpeer-scripteditor\experimental\index.html` in your browser
*  copy the content you want to edit into the editor component of the page, after you are done paste the content back into your text editor
*  in the editor, you can type the following commands to produce Unicode characters
   | Tables        | Are           | Cool  |
   | ------------- |:-------------:| -----:|
   | col 3 is      | right-aligned | $1600 |
   | col 2 is      | centered      |   $12 |
   | zebra stripes | are neat      |    $1 |

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |



