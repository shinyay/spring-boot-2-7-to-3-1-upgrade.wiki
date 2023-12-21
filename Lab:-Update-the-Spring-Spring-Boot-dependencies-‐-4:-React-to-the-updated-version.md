4: React to the updated version
As with a previous lab, our only reaction is to document the current state of the application and the actions we've taken so far.

Clean up the unneeded <version>.

We've proven that Spring is managing the spring-data-jdbcdependency.

Let's delete the commented-out <version> tag.

<dependency>
   <groupId>org.springframework.data</groupId>
   <artifactId>spring-data-jdbc</artifactId>
</dependency>
Update our notes.

Add a new heading Remove hard-coded Spring/Spring Boot Dependencies section to our `upgrade-notes.md" file:

## Remove hard-coded Spring/Spring Boot Dependencies

- remove hardcoded `spring-data-jdbc` version
- Code Compiles, No Errors or Warnings
With that, we're done fixing Spring managed dependencies!