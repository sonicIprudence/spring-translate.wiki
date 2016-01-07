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

       授权端点是用于服务请求进行授权。默认的URL：/oauth/authorize。

      `TokenEndpoint` is used to service requests for access tokens. Default URL: /oauth/token.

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