Welcome to the lab5-maven-5930-f21-cyakomi1 wiki!

-PART 1-
pom.xml key sections:
- overall project (surrounds entire file)
- properties
- build (has plugins and plugin details such as execution, artifacts, etc.)
- dependencies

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
