Welcome to the spring-translate wiki!
OAuth 2 Developers Guide  开发者指南

### Introduction  介绍

This is the user guide for the support for OAuth 2.0. For OAuth 1.0, everything is different, so see its user guide.

这是对OAuth 2.0支持的用户指南，和OAuth 1.0相比，一切都是不同的，所以接下来看下此用户指南。

This user guide is divided into two parts, the first for the OAuth 2.0 provider, the second for the OAuth 2.0 client. For both the provider and the client, the best source of sample code is the integration tests and sample apps.

这个用户指南被分为两部分，第一个是对于OAuth 2.0提供者，第二个是对于OAuth 2.0客户端。对于提供者和客户端来说，示例代码的最佳来源是集成测试和示例应用程序

***



### OAuth 2.0 Provider  OAuth 2.0提供者

The OAuth 2.0 provider mechanism is responsible for exposing OAuth 2.0 protected resources. The configuration involves establishing the OAuth 2.0 clients that can access its protected resources independently or on behalf of a user. The provider does this by managing and verifying the OAuth 2.0 tokens used to access the protected resources. Where applicable, the provider must also supply an interface for the user to confirm that a client can be granted access to the protected resources (i.e. a confirmation page).

OAuth的2.0提供机制是负责公开OAuth2.0的受保护资源。配置包括建立可以单独或代表用户访问其受保护的资源的OAuth 2.0客户端。提供者通过管理和检查 用来访问受保护资源的OAuth2.0 tokens来做到这个。提供者还必须提供一个接口，用于用户确认“客户端可以被授权访问受保护的资源”（例如一个确认页面）

***

### OAuth 2.0 Provider Implementation  --OAuth 2.0 提供者 实现

The provider role in OAuth 2.0 is actually split between Authorization Service and Resource Service, and while these sometimes reside in the same application, with Spring Security OAuth you have the option to split them across two applications, and also to have multiple Resource Services that share an Authorization Service. The requests for the tokens are handled by Spring MVC controller endpoints, and access to protected resources is handled by standard Spring Security request filters. The following endpoints are required in the Spring Security filter chain in order to implement OAuth 2.0 Authorization Server:
  
OAuth 2.0里面的提供者角色在授权服务和资源服务之间实际上是分割的，虽然有时这些是驻留在同一应用程序中的，使用Spring Security OAuth您可以选择将它们跨两个应用程序拆分，也可以具有共享的授权服务的多个资源服务。对于令牌的请求由Spring MVC 控制器端点来进行处理，另外访问受保护资源是通过标准的Spring Security要求的过滤器来进行处理的。以下端点被要求在Spring Security的过滤器链，以实现的OAuth2.0授权服务器：

      `AuthorizationEndpoint` is used to service requests for authorization. Default URL: /oauth/authorize.
      `TokenEndpoint` is used to service requests for access tokens. Default URL: /oauth/token.
       
       授权端点是用于服务请求进行授权。默认的URL：/oauth/authorize。
       令牌端点是用于服务请求进行访问令牌。默认的URL：/oauth/token。

The following filter is required to implement an OAuth 2.0 Resource Server:

接来的过滤器被要求实现一个 OAuth2.0 资源服务器：

   The OAuth2AuthenticationProcessingFilter is used to load the Authentication for the request given an authenticated access token.

   该OAuth2AuthenticationProcessingFilter用于加载给定的身份验证的访问令牌身份验证的请求
For all the OAuth 2.0 provider features, configuration is simplified using special Spring OAuth @Configuration adapters.
 
 对于所有的OAuth 2.0 提供者功能来说，配置是使用特殊的Spring OAuth的@Configuration适配器进行简化的。

There is also an XML namespace for OAuth configuration, and the schema resides at 
另外还有一个OAuth 配置的XML命名空间，这个schema在

http://www.springframework.org/schema/security/spring-security-oauth2.xsd. The namespace is 这个命名空间在http://www.springframework.org/schema/security/oauth2.

### Authorization Server Configuration   授权服务器配置

***


   As you configure the Authorization Server, you have to consider the grant type that the client is to use to obtain an access token from the end-user (e.g. authorization code, user credentials, refresh token). The configuration of the server is used to provide implementations of the client details service and token services and to enable or disable certain aspects of the mechanism globally. Note, however, that each client can be configured specifically with permissions to be able to use certain authorization mechanisms and access grants. I.e. just because your provider is configured to support the "client credentials" grant type, doesn't mean that a specific client is authorized to use that grant type.

  当你配置授权服务器时，你不得不考虑客户端用来获得最终用户的访问令牌的交付式(例如授权代码，用户凭证，刷新令牌)。服务器的配置被用来提供客户端细节服务的实现和令牌服务，并启用或禁用全局机制其中的某些方面。但是请注意，每个客户端可以用权限进行特殊配置用来使用某些授权机制和访问发放。例如，就是因为你的提供者被配置成支持 这个”客户端凭证“ 发放形式，并不意味着一个特定的客户端被授权使用该交付式。

 The @EnableAuthorizationServer annotation is used to configure the OAuth 2.0 Authorization Server mechanism, together with any @Beans that implement AuthorizationServerConfigurer (there is a handy adapter implementation with empty methods). The following features are delegated to separate configurers that are created by Spring and passed into the AuthorizationServerConfigurer:
   
 这个@EnableAuthorizationServer 注解被用来配置OAuth2.0 授权服务器机制，和任何@Beans 来实现 AuthorizationServerConfigurer(有一个带有空方法的方便接口实现)。以下功能都委托给由Spring产生并传递到AuthorizationServerConfigurer 分离配置：
      `ClientDetailsServiceConfigurer`: a configurer that defines the client details service. Client details can be  initialized, or you can just refer to an existing store.
      `AuthorizationServerSecurityConfigurer`: defines the security constraints on the token endpoint.
      `AuthorizationServerEndpointsConfigurer`: defines the authorization and token endpoints and the token services.
       
      `ClientDetailsServiceConfigurer`:一个定义客户端细节服务的配置器。客户端细节可以被初始化，或者你可以参考一个已经存在的。
      `AuthorizationServerSecurityConfigurer`: 定义了在令牌端点的安全约束.
      `AuthorizationServerEndpointsConfigurer`: 定义了授权和令牌端点和令牌服务.

    An important aspect of the provider configuration is the way that an authorization code is supplied to an OAuth client (in the authorization code grant). A authorization code is obtained by the OAuth client by directing the end-user to an authorization page where the user can enter her credentials, resulting in a redirection from the provider authorization server back to the OAuth client with the authorization code. Examples of this are elaborated in the OAuth 2 specification.
   
      提供者配置的一个重要的方面是授权代码被提供给一个OAuth客户端的方式（在授权码发放中）。一个授权代码是由OAuth客户端通过引导终端用户到一个用户可以输入他的凭证的授权页面获得的，结果导致一个重定向从提供者授权服务器带着授权码回到OAuth客户端，这方面的例子都阐述了OAuth2规范。

     In XML there is an <authorization-server/> element that is used in a similar way to configure the OAuth 2.0 Authorization Server.
     在XML中有一个<authorization-server/> 元素以一个简单的方式来配置OAuth2.0授权服务器。

    ###  Configuring Client Details   配置客户端详细信息
      The ClientDetailsServiceConfigurer (a callback from your AuthorizationServerConfigurer) can be used to define an in-memory or JDBC implementation of the client details service. Important attributes of a client are：
       
      这个ClientDetailsServiceConfigurer（一个从你的AuthorizationServerConfigurer的回调）可以被用来定义这个客户端详细细节服务的一个内存实现或者JDBC实现。一个客户端的重要属性有：
      
      `clientId`: (required) the client id.
      `secret`: (required for trusted clients) the client secret, if any.
      `scope`: The scope to which the client is limited. If scope is undefined or empty (the default) the client is not limited by scope.
      `authorizedGrantTypes`: Grant types that are authorized for the client to use. Default value is empty.
      `authorities`: Authorities that are granted to the client (regular Spring Security authorities).

      `clientId`: (必选) 客户端id.
      `secret`: (授信客户端必选) 客户端加密, 如果有的话。
      `scope`: 客户端被限制的范围。如果这个范围是未定义的或者空的（默认）这个客户端是不被范围限制的。
      `authorizedGrantTypes`: 授予被授权为客户端使用的类型。默认值为空。
      `authorities`: 认证给客户的授权（正规Spring Security authorities）。

      Client details can be updated in a running application by access the underlying store directly (e.g. database tables in the case of JdbcClientDetailsService) or through the ClientDetailsManager interface (which both implementations of ClientDetailsService also implement).
     客户端详细信息通过可以在运行的应用程序通过访问底层的存储直接（在JdbcClientDetailsService的情况下，例如数据库表），或通过客户端详细信息管理器界面（其中ClientDetailsService既实现还实现）更新。

     NOTE: the schema for the JDBC service is not packaged with the library (because there are too many variations you might like to use in practice), but there is an example you can start from in the test code in github.

     注意：这个JDBC服务没有在类库中被打包（因为可能在练习中你喜欢用的会有许多不同的版本），但是在github中你有从一个测试代码中得到一个例子。
      
     ### Managing Tokens  管理令牌
The AuthorizationServerTokenServices interface defines the operations that are necessary to manage OAuth 2.0 tokens. Note the following:

   这个授权服务器令牌服务接口定义了必要管理OAuth2.0令牌的操作。注意下面：

     When an access token is created, the authentication must be stored so that resources accepting the access token can reference it later.
     The access token is used to load the authentication that was used to authorize its creation.
     当一个访问令牌创建，授权必须被存储起来以便让接受这个访问令牌的资源 可以稍后引用它。
     这个访问令牌是用来加载被用来授权它自己的创建的认证。

    When creating your AuthorizationServerTokenServices implementation, you may want to consider using the DefaultTokenServices which has many strategies that can be plugged in to change the format and storage of access tokens. By default it creates tokens via random value and handles everything except for the persistence of the tokens which it delegates to a TokenStore. The default store is an in-memory implementation, but there are some other implementations available. Here's a description with some discussion of each of them

    当创建你的认证服务器令牌服务实现的时候，你可能要考虑使用DefaultTokenServices因为它具有可以插入到更改访问令牌的格式和存储的诸多策略。默认情况下，通过创建随机值令牌和处理一切除了代表一个TokenStore的令牌的持久性，这个默认存储是一个内存实现，但是有其他可能的实现方式。这有一个关于他们各自讨论的描述：
    The default InMemoryTokenStore is perfectly fine for a single server (i.e. low traffic and no hot swap to a backup      server in the case of failure). Most projects can start here, and maybe operate this way in development mode, to make it easy to start a server with no dependencies.
   
     这个默认的内存令牌存储对于一个单独服务器是相当不错的（即低流量和无热交换到备份服务器发生故障的情况下）。大多数项目可以从这开始，可能在开发模式下操作这个方式，可以很容易启动服务器，没有依赖关系。
  
    The JdbcTokenStore is the JDBC version of the same thing, which stores token data in a relational database. Use the JDBC version if you can share a database between servers, either scaled up instances of the same server if there is only one, or the Authorization and Resources Servers if there are multiple components. To use the JdbcTokenStore you need "spring-jdbc" on the classpath.
     JDBC令牌存储是同样的JDBC版本，可以在一个关系型数据库存储令牌数据。用这个JDBC版本你可以在服务器中使用一个数据库，或者放大同一个服务器的实例们，如果仅仅只有一个，或者授权和资源服务器如果有多个组件。为了用JDBC令牌存储你需要在classpath 有”spring-jdbc“.

     The JSON Web Token (JWT) version of the store encodes all the data about the grant into the token itself (so no back end store at all which is a significant advantage). One disadvantage is that you can't easily revoke an access token, so they normally are granted with short expiry and the revocation is handled at the refresh token. Another disadvantage is that the tokens can get quite large if you are storing a lot of user credential information in them. The JwtTokenStore is not really a "store" in the sense that it doesn't persist any data, but it plays the same role of translating betweeen token values and authentication information in the DefaultTokenServices.

    JSON web 令牌（JWT）的存储的版本编码所有关于授权到令牌本身的数据（所以没有后端存储在所有这是一个显著优势）。一个缺点就是你不能轻易插销一个访问令牌，所以他们可以在一个短的有效期内被发放和这个撤销方式是用刷新令牌来处理的。另一个缺点就是如果你正在存储大量的用户凭证信息在它里面令牌会变得很大。这个JwtTokenStore事实不是一个真正的存储因为他没有持久化任何数据，但是他可以在DefaultTokenServices令牌值和认证信息之间进行转换中扮演同样的角色。

    NOTE: the schema for the JDBC service is not packaged with the library (because there are too many variations you might like to use in practice), but there is an example you can start from in the test code in github. Be sure to @EnableTransactionManagement to prevent clashes between client apps competing for the same rows when tokens are created. Note also that the sample schema has explicit PRIMARY KEY declarations - these are also necessary in a concurrent environment.
    注意： JDBC服务的模型是不在类库中被打包的（因为可能在练习中你喜欢用的会有许多不同的版本）
    


 