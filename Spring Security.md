# System Security

![Made with Spring Security](Assets/made-with-spring-security.svg)

## User Login Flow (Google third party sign-in)
Server-side user authentication and authorization using JSON Web Tokens (JWT) serve as a compact third-party sign-in way for securely transmitting information in JSON format.
<p align="center">
    <img src="Assets/Login_Flow.png" alt="Project Structure" width=85% height=85%/>
</p>

### JWT Token
JWT is composed of three components: 
* **Header** contains information on the type of the token and the signing algorithm. 
* **Payload** contains statements about an entity and additional metadata 
* **Signature** is used to verify that the sender of the JWT is who they say they are and to ensure that the message wasn't tampered with along the way. 

Once a user is logged in, each subsequent request will include the JWT in the HTTPS header so the backend will get the user's information.

### Frontend Authentication Phase
1. The user clicks on "Login in with Google" on the Tourify interface. Tourify then redirects the user to Google's OAuth authentication page. The redirection request includes the `client_id` parameter, which represents Tourify's client ID, and the `redirect_uri`, which specifies the URL where the user will be returned after authentication.
2. After successful Google authentication, the frontend retrieves the `access_token` & `id_token`.

### Backend User Authentication & Authorization**
1. All JWT tokens is originated from Google (frontend).
2. The frontend attaches the JWT token to all HTTPS headers for user identity confirmation.
3. The backend Spring Security intercepts and validates these tokens through the `SecurityFilterChain` and a custom `AuthConfig` filter.

In this flow the user's identity is confirmed and authorized seamlessly. Using JWT tokens offers secure information exchange and easy session management. It's crucial that this secret is only known to the server and never exposed to clients.

## Spring Security
The backend service has been fortified to ensure that every API endpoint is safeguarded against unauthorized access. 
<p align="center">
    <img src="Assets/Secrurity.png" alt="Project Structure" width=80% height=80%/>
</p>
As shown in the diagram, the security chain (JWT AuthFilter) serves as a crucial component. This filter intercepts incoming requests and examines the **`Id_token`** present in the HTTPS request header. Upon successful verification, the request is passed on to the dispatcher servlet and the context holder is updated which will grant the current user access permissions. If the user is not authorized the http 403 user not authorized will be returned. 

The security filter chain mechanism also paves the way for potential integrations with more third-party sign-in in the future.

### Implementation of User Security
The User security is configed using the below three classes.

`ApplicationConfig.class`  `JWTAuthenticationFilter.class`  `WebSecurityConfig.class`

### Security Policy -`WebSecurityConfig.class` 
Spring security's configuration class allow the user to set the CORS and API protection etc.,.

```
    @Bean
    public SecurityFilterChain securityFilterChain (HttpSecurity http) throws Exception {

        http
                // config CORS and CSRF
                .cors(withDefaults())             // by default uses a Bean by the name of corsConfigurationSource
                .csrf(csrf -> csrf.disable())     // disable csrf - Allow POST/PUT/etc request

                // config the server to be stateless (authenticate every request via a token and do not require a session to keep the user context)
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))

                // config the security policy for API
                .authorizeRequests(authorize -> authorize
                        // Allow public access to swagger
                        .requestMatchers("/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**", "/webjars/**").permitAll()
                        // Allow public access to certain endpoint
                        .requestMatchers("/user/**", "/attraction/**").permitAll()
                        // Require authentication for all other requests
                        .anyRequest().authenticated())
                .authenticationProvider(authenticationProvider)
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
```
* `private final JWTAuthenticationFilter jwtAuthFilter;` Inject the JWTAuthenticationFilter in this class to invoke and start the user authentication process.
* `.authorizeRequests.requestMatchers().permitAll()` method will release the following api endpoint to public accessible which won't need user authentication.
* `.authorizeRequests.anyRequest().authenticated())` method will set the rest of the apis needs to be authentication to access
* `.addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);` will add a _JWTAuthenticationFilter_ to the security filter chain.

#### Security Filter Chain
The security filters in the _SecurityFilterChain_ are beans registered with FilterChainProxy. An application can have multiple SecurityFilterChain. FilterChainProxy uses the RequestMatcher interface on HttpServletRequest to determine which SecurityFilterChain needs to be called.
By implementing chains will allow us to integrate more third party sign-in in the future.
<p align="center">
    <img src="Assets/Security_Chain.png" alt="Project Structure" width=35% height=35%/>
</p>

### Authentication Filter - `JWTAuthenticationFilter.class`

```
@Component
@RequiredArgsConstructor
public class JWTAuthenticationFilter extends OncePerRequestFilter {

    private final UserService userService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain
    ) throws ServletException, IOException {
        if (request.getServletPath().contains("/api/v1/auth")) {
            filterChain.doFilter(request, response);
            return;
        }
        //Extract the authHeader from the request passed from the front end
        final String authHeader = request.getHeader("Authorization");
        // return the response if can't extract the authHeader
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }
        //Extract the JWT String from the authHeader
        final String jwt;
        jwt = authHeader.substring(7);
        System.out.println("Filter - loading the JWTAuthenticationFilter...     JWT:"+jwt);
        // Check whether the user exist in the database
        final UserDO userDO;
        try {
            userDO = userService.validateToken(jwt); // the method will return null if the input isn't a valid token.
            System.out.println("Filter - loading the User using JWT:"+userDO.toString());
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
        // If the user info can be extracted from JWT(means the token is valid) and user haven't been authenticated yet
            // (If the user have been authenticated, Won't have to go through all the process)
        if (userDO != null && SecurityContextHolder.getContext().getAuthentication() == null){
            System.out.println("Filter - successful retrieved the User and User haven't been authenticated");
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userDO.getUser_id());
            System.out.println("Filter - retrieve the user info from the database"+userDetails.toString());
            // Grant the user with access (UsernamePasswordAuthenticationToken object is used by Spring Security to represent the authentication of a user.)
            UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                    userDetails,
                    null,
                    userDetails.getAuthorities()
            );
            authToken.setDetails(
                    new WebAuthenticationDetailsSource().buildDetails(request)
            );
            // In the end use the SecurityContextHolder to give access to user(which is authToken)
            SecurityContextHolder.getContext().setAuthentication(authToken);
        }
        // doFilter() is typically used within a custom filter to allow Spring Security's filter chain to continue processing after the custom filter's own logic has been executed.
        filterChain.doFilter(request, response);
    }
}
```
Certainly! Here's a refined version for your GitHub tech report:

1. The filter initiates by attempting to extract the `id_token` from the HTTPS header. If unsuccessful, it proceeds without the token, continuing to the next chain.
2. Upon successful extraction, the filter verifies the user's existence in the database and fetches the corresponding details.
3. Post-retrieval, the system aims to authenticate the user. It constructs a `UsernamePasswordAuthenticationToken` object based on the current user's data. This token is then passed to the security context holder to grant the user authorization.


### User Checking -`ApplicationConfig.class`
```
@Bean
    public UserDetailsService userDetailsService() {
        return new UserDetailsService() {
            @Override
            public UserDetails loadUserByUsername(String userId) throws UsernameNotFoundException {
                UserDO userDO =  userRepository.findUserById(userId);
                if (userDO != null){
                    return userDO;
                }
                else {
                    throw new UsernameNotFoundException("User not found");
                }
            }
        };
    }
```
I've defined a bean for UserDetailsService within the ApplicationConfig class. This service is used for the _JWTAuthenticationFilter_ as it facilitates user data retrieval.

The loadUserByUsername method accepts a userId as its parameter and attempts to fetch the corresponding user details from the database using the userRepository.findUserById(userId) method.
If a match is found, the user details are returned as an instance of UserDO. However if no user corresponds to the provided userId, the system raises a UsernameNotFoundException, ensuring user won't be authorized and return a 403 response.

