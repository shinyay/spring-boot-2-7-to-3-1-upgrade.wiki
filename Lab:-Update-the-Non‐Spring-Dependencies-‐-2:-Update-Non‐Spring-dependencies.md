2: Update Non-Spring dependencies
Again, we'll use SCAR to iteratively update our non-Spring dependencies.

Make a Small change
Locate hard-coded non-Spring dependencies.

Open pom.xml and search through the dependencies within.

Can you find any hard-coded non-Spring versions?

org.projectlombok
We found one! Look at lombok -- its version is hard-coded.

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.22</version>
</dependency>
Check it out in the dependency tree, too:

[~/exercises] $ ./mvnw dependency:tree | grep lombok

[INFO] +- org.projectlombok:lombok:jar:1.18.22:compile
Let's see if Spring will manage this for us or not.

Comment out the <version> tag.

Go back to the pom.xml and comment-out the hard-coded lombok version:

org.projectlombok
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <!-- <version>1.18.22</version> -->
</dependency>
That's the first one! Let's compile and assess before searching for other non-Spring dependencies with hard-coded versions.