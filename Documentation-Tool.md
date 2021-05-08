# Documentation Tool: JavaDoc

## How JavaDoc works in Eclipse:
1. In Eclipse IDE, select Generate Javadoc from Project menu.

2. Specify location of the javadocprogram on your computer. Typically, it is located under JAVA_HOME’s bin directory. For example, C:\Program Files\Java\jdk1.7.0_21\bin\javadoc.exe, on Windows platform.

3. Select the project and packages for which you want to generate Javadoc.

4. Narrow down the source files whose Javadocs will be generated (All files are selected by default).

5. Limit what class members which will have Javadocs generated, by choosing the visibility (access modifier). For example: If Public is chosen, then only public methods will have Javadocs generated. If Protected is chosen, then only protected and public methods will have Javadocs generated, and so on.

6. Specify the destination directory where the Javadocs will be put in.

7. Click Next.

8. The next screen allows us to specify some arguments and options for the javadoc tool, such as document title (1); document structure (2); documenting tags (3); JAR files and projects to which referenced links are generated (4); and stylesheet for the document (5)

9. At least you should specify the document title, leave others as default, and then click Next.

10. In the next screen, we can optionally specify the overview document (1); VM options (2); Extra javadoc options (3)

11. If you want to reuse the settings for future exports (recommended), check the option “Save the settings of this Javadoc export as an Ant script” (4) and specify the location of the generated Ant build file. This option would be helpful as we tend to generate the Javadocs many times when the project evolves.

12. If the option “Open generated index file in browser” (5) is checked, then Eclipse will open the generated document in its internal web browser.

13. Click Finish, it may take a while for Eclipse to execute the JavaDoc tool to parse the source files and generate all the necessary stuffs, and we end up with a nice documentation. 

### For example:
![](https://mail.codejava.net/images/articles/ides/eclipse/javadoc/sample_javadoc.png)
