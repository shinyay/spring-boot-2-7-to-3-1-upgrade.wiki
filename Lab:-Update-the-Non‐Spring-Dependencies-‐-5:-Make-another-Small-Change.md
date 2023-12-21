5: Make another Small Change
We found at least one hard-coded non-Spring dependency. Are there any others? Let's keep looking through the pom.xml and find out.

Keep searching through pom.xml.

Open up pom.xml and see if there are any other hard-coded non-Spring dependencies.

com.itextpdf
Look at the itextpdf dependency, its version is explicitly stated!

<dependency>
    <groupId>com.itextpdf</groupId>
    <artifactId>itextpdf</artifactId>
    <version>5.5.13.3</version>
</dependency>
Let's see if Spring will manage this one for us, too.

Comment out the explicit itextpdf version and Assess.

...
<artifactId>itextpdf</artifactId>
<!-- <version>5.5.13.3</version> -->
...
Let's Assess by seeing what the dependency tree says:

 [~/exercises] $ ./mvnw dependency:tree | grep itextpdf

 [ERROR] 'dependencies.dependency.version' for com.itextpdf:itextpdf:jar is missing. @ line 76, column 15
 [ERROR]     'dependencies.dependency.version' for com.itextpdf:itextpdf:jar is missing. @ line 76, column 15
Oh no! We're getting errors about a missing itextpdf JAR file. It looks like Spring is not going to manage this one for us.

Let's implement the best practice of using Maven Properties to centrally manage this dependency's version.