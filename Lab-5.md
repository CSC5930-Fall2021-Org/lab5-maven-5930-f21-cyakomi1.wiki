Welcome to the lab5-maven-5930-f21-cyakomi1 wiki!

-PART 1-
pom.xml key sections:
* overall project (surrounds entire file)
* properties
* build (has plugins and plugin details such as execution, artifacts, etc.)
* dependencies

-PART 2-
Output:
`[INFO] Scanning for projects...`
`[INFO] `
`[INFO] ------------------------< edu.studio:maven-lab >------------------------`
`[INFO] Building maven-lab 0.0.1-SNAPSHOT`
`[INFO] --------------------------------[ jar ]---------------------------------`
`[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/2.5/maven-clean-plugin-2.5.pom`
`[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/2.5/maven-clean-plugin-2.5.pom (3.9 kB at 10 kB/s)`
`[INFO] `
`[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---`
`[INFO] Deleting C:\github-repo\lab5-maven-5930-f21-cyakomi1\target`
`[INFO] ------------------------------------------------------------------------`
`[INFO] BUILD SUCCESS`
`[INFO] ------------------------------------------------------------------------`
`[INFO] Total time:  1.013 s`
`[INFO] Finished at: 2021-10-21T15:05:50-04:00`
`[INFO] ------------------------------------------------------------------------`

It appears that running the project took a snapshot of the maven-lab, it ran JAR and downloaded a plugin, then deleted some file/folder from the repo. The build recorded a success and as well as how long it took to run and when it finished.

Maven build...
* Was your build successful? Yes!
* Where is the compiled code (i.e., where are the *.class files), according to the
* output? C:\github-repo\lab5-maven-5930-f21-cyakomi1\target\classes
* Outside of Eclipse, navigate to the directory in your answer to (b). (Hint: Right-click project->Show In->System Explorer.) How many compiled source classes are there? How many compiled test classes? Is this what you expected? There is one class in there called ConsoleApp.class located at C:\github-repo\lab5-maven-5930-f21-cyakomi1\target\classes\edu\studio\sample. The output said it was compiling only one source file, so I only expected to see one. However, I did not realize that there would be 3 additional folders that would hold the class.
* Copy the Console output to your Lab Report. (Omit any SLF4J warnings from the
output.)
`[INFO] Scanning for projects...`
`[INFO] `
`[INFO] ------------------------< edu.studio:maven-lab >------------------------`
`[INFO] Building maven-lab 0.0.1-SNAPSHOT`
`[INFO] --------------------------------[ jar ]---------------------------------`
`[INFO] `
`[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---`
`[INFO] `
`[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---`
`[INFO] Using 'UTF-8' encoding to copy filtered resources.`
`[INFO] skip non existing resourceDirectory C:\github-repo\lab5-maven-5930-f21-cyakomi1\src\main\resources`
`[INFO] `
`[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---`
`[INFO] Changes detected - recompiling the module!`
`[INFO] Compiling 1 source file to C:\github-repo\lab5-maven-5930-f21-cyakomi1\target\classes`
`[INFO] ------------------------------------------------------------------------`
`[INFO] BUILD SUCCESS`
`[INFO] ------------------------------------------------------------------------`
`[INFO] Total time:  1.367 s`
`[INFO] Finished at: 2021-10-21T15:11:06-04:00`
`[INFO] ------------------------------------------------------------------------`

After running Maven clean again, the target folder was deleted.

After running Maven Test:
* Was anything new compiled this time? What was it and where is it located? Two source files were compiled. One is located in C:\github-repo\lab5-maven-5930-f21-cyakomi1\target\classes and the other is in C:\github-repo\lab5-maven-5930-f21-cyakomi1\target\test-classes.
* Did your tests pass? Yes, the test passed.
* How many tests were run? Name the test(s). Only one test ran, it was called "edu.studio.sample.SampleTest"
* Search the Console output for the word “plugin”. List all plugins found in the output
in your Lab Report.
> --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab --- 
> --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
> --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-lab ---
> --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-lab ---
> --- maven-surefire-plugin:2.22.2:test (default-test) @ maven-lab ---
