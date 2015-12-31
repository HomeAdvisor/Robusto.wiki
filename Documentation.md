# API Client Framework Design

This page highlights the core components of the API Client Framework.

## ApiComand

This is the core building block for executing remote commands. It extends **HystrixCommand** so you can invoke it using the standard Hystrix mechanisms (execute, queue, observe). It implements the abstract run method from **HystrixCommand**, which does the following:

1. Check for data in command cache to avoid remote service call (if applicable).
2. Setup Spring Retry context.
3. Call your custom **UriProvider** and **RemoteServiceCallback**.
4. Put result in command cache before returning to client (if applicable).

This class provides a fluent Builder class to easily build commands, and you'll see that many of the concrete client implementations (like SpringRestClient in ha-api-client-spring) provide helper methods for creating new **ApiCommand** instances while hiding most of the boiler plate setup.

## UriProvider

This interface provides a mechanism for discovering remote services using any lookup strategy you like. At HomeAdvisor, we use [Apache Curator](http://curator.apache.org/curator-x-discovery/index.html) for our service registration and discovery, so we use the **CuratorUriProvider** in ha-api-client-curator, but the core library also includes a **ConstantUriProvider** implementation that simply uses the same URI for all remote service calls. This is useful if you want to point your client at a load balanced IP/address that never changes.

The single method of this interface takes a **RemoteServiceCallback**, to which it should pass in an appropriate URL after doing any service discovery or lookup:

`public interface UriProvider<T>`<br/>
`{`<br/>
`   T execute(RemoteServiceCallback<T> callback);`<br/>
`}`

## RemoteServiceCallback

This interface provides the mechanism for executing remote service calls using a URL from the **UriProvider**. This is where you should provide the HTTP client of your choice, or whatever transport you plan to use. At HomeAdvisor we use [Spring Web Client](https://spring.io/guides/gs/consuming-rest/) quite heavily, but in the past have also used [Jersey Client](https://jersey.java.net/). Not being tied to a specific provider or protocol is what makes the API Client Framework so flexible.

This interface has a single method, which is invoked by the **UriProvider** after it determines a suitable URL to use:

`public interface RemoteServiceCallback<T>`<br/>
`{`<br/>
`   T run(String url);`<br/>
`}`

## AbstractApiClient

This abstract class can be used as a starting point for builder API clients. It is not required to build and execute **ApiCommand**s, but is intended to tie together some of the concepts available in the framework such as command caching and configuration. The **SpringRestClient** is extension of this class available in ha-api-client-spring, and it uses Spring Web Client to execute HTTP calls. It also provides several helper commands for quickly building **ApiCommand**s.

## ClientConfiguration

This class provides a basic set of configuration options that are pertinent to every client, though your own clients can certainly ignore what they don't need from here. It provides reasonable defaults for Hystrix and Spring Retry, as well as some generic connect and read timeout values and settings for command caching.

Extensions of **AbstractApiClient** can and should create extensions of this class that provide both new configuration values that are specific to their needs, as well as different ways to obtain configuration values. For example, at HomeAdvisor, we have a custom extension of this class that obtains configuration from the application environment. But you could also extend this class to get configuration from external sources such as [Spring Cloud](http://cloud.spring.io/spring-cloud-config/) or [Netflix Archaius](https://github.com/Netflix/archaius)