As the three classes share a similar functionality, an interface that will have to be implemented
by all of them will be defined. It will define the following methods:

* **void addSentence(String sentence);** Add one statement to the list of stored
statements which will be the whole text to be analyzed.

* **void solve(String del);** Re-build the index structure using delimiters given in
del from the text stored in statements.

* **void consoleIndexPrint());** Print the index in the console.

* **void indexPrint(PrintWriter pw);** Print the index in the pw
PrintWriter.