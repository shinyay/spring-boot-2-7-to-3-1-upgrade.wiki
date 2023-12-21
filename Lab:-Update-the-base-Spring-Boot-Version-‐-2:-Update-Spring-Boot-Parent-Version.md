2: Update Spring Boot Parent Version
With any luck we only need to make one change: updating the spring-boot-starter-parent version in our pom.xml.

To reinforce the SCAR method, you'll make a series of Small changes and you'll continually be Compiling, Assessing, and Reacting to the output you see.

Note: At the time of this writing, the current Spring Boot 3.1.x version is 3.1.3.

Make a Small Change.
The first Small change consists of updating the Spring Boot Parent Starter version.

The current pom.xml looks like this:

spring-boot-starter-parent
<parent>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-parent</artifactId>
      <version>2.7.14</version> <!-- <=== Update this! -->
      <relativePath/> <!-- lookup parent from repository -->
</parent>
The updated pom.xml should look like this:

<parent>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-parent</artifactId>
      <version>3.1.3</version> <!-- <=== Updated! -->
      <relativePath/> <!-- lookup parent from repository -->
</parent>
Well that was easy! Now let's compile.