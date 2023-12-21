2: Adding the Spring Boot Property Migrator
Let's add the spring-boot-properties-migrator dependency, and use it to find any deprecated properties.

Make a Small Change
Add the spring-boot-properties-migrator dependency to the pom.xml

Developer Tools
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-properties-migrator</artifactId>
    <scope>runtime</scope>
</dependency>