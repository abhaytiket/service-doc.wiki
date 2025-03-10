## **Getting Started**
1. Clone the repository.
2. Configure the database in `application.properties`.
3. Run the application using your IDE or `mvn spring-boot:run`.
4. Use tools like Postman or cURL to interact with the endpoints.

## **Authentication**
This service is protected using **Basic HTTP Authentication**.

### **Configuration Steps**
1. Add Spring Security dependency to your `pom.xml` or `build.gradle`.
2. Create a `SecurityConfig` class to configure HTTP basic auth.
3. Define your users and roles in the `SecurityConfig`.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable()
            .authorizeRequests()
            .antMatchers("/users/**", "/departments/**").authenticated()
            .and()
            .httpBasic();
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.inMemoryAuthentication()
            .withUser("admin").password("{noop}password").roles("ADMIN");
    }
}
```

## **Contribution and Documentation**
- **GitHub Wiki**: Documentation updates should be made in the [GitHub Wiki](#).
- **Issue Tracking**: Report bugs and feature requests via GitHub Issues.
- **Mermaid.js**: Use Mermaid.js for diagrams in the Wiki.
