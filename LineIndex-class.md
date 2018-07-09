This class extends AbstractIndex. In addition to the statements inherited, it will take
a map named index where keys are words and values are sets storing the line number where
a word is in the text. I will also develop:

* A constructor that will create and initialize all the structures.

* The overridden **public void solve(String del)** that goes over the
statements and fill the index map as expected.

* The overridden **public void indexPrint(PrintWriter pw)** that will print the
expected output.