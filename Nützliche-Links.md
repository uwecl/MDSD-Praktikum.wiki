## EMF

* [http://www.vogella.com/tutorials/EclipseEMF/article.html](http://www.vogella.com/tutorials/EclipseEMF/article.html)
* [https://www.eclipse.org/ecoretools/doc/index.html](https://www.eclipse.org/ecoretools/doc/index.html)

### Metamodel Editor
* [http://www.kermeta.org/docs/html.chunked/KermetaEMFTutorial/ch03.html](http://www.kermeta.org/docs/html.chunked/KermetaEMFTutorial/ch03.html)

* [http://eclipsesource.com/blogs/tutorials/emf-tutorial/](http://eclipsesource.com/blogs/tutorials/emf-tutorial/)

...you need to change, in the Properties tab of your genmodel, the model directory, in order to avoid weird behavior (particularly if the project you are working in was not set as a “Java project”) : please change the property called Model Directory (in the Model folder), to /MyFirstEMFSamples.model/src, so that the EMF source code is generated in a new empty project that will exclusively contain this source code.


