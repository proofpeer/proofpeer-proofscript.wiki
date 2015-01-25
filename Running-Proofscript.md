Currently there is only one implementation of ProofScript available: a naive interpreter which executes a collection of theory files in batch mode. Here we describe how to set up and use this interpreter.

Setup
-----
Assuming you have [[SBT (Scala Build Tool)|http://www.scala-sbt.org/]] installed, you can compile the interpreter as follows:

    git clone https://github.com/proofpeer/proofpeer-general.git
    cd proofpeer-general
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

This tells the interpreter to search through the `proofpeer-proofscript/scripts` directory and treat all .thy files it finds there or in one of its subdirectories as a ProofScript theory. Note that `scripts` is treated as a base directory; the namespace of a theory depends on the location of the theory file within its base directory.

You can give multiple base directories as arguments to the interpreter, for example:

    sbt "run scripts /Users/kwisatzhaderach/tests"

The above commands will execute all theories found in the specified base directories. To execute only certain theories, specify first all base directories, then an exclamation mark, and then all namespaces which should be considered when executing, for example, to only execute the root theory:

    sbt "run scripts ! \root"

or to execute all theories in the bootstrap namespace:

    sbt "run scripts ! \bootstrap"

The interpreter uses incremental compilation and does not normally display output for theories which have just been loaded instead of actually just executed. The exception is when you specify explicit namespaces as in the above, then the output for all such theories is displayed even if they have been loaded instead of executed.

Editing Scripts
---------------
There is no good editing solution yet for editing proof scripts, here is a workaround until something becomes available: 

*  do `git clone https://github.com/proofpeer/proofpeer-scripteditor.git` to get the editor component of ProofPeer
*  open the page `proofpeer-scripteditor\experimental\index.html` in your browser
*  copy the content you want to edit into the editor component of the page, after you are done paste the content back into your text editor



