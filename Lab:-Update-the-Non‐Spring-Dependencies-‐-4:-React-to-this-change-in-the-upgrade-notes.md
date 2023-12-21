4: React to this change in the upgrade notes
We were pleasantly surprised that Spring is managing lombok for us.

Clean up the unneeded <version>.

Let's delete the commented-out <version> for lombok:

<version>1.18.22</version>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
Update our notes.

Add a new heading titled Update Non Spring/Spring Boot Managed Dependencies:

## Update Non Spring/Spring Boot Managed Dependencies

- remove hardcoded `lombok` version
- Code Compiles, No Errors or Warnings