# Awesome Aspire [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!--lint disable double-link-->

[<img src="aspire-logo-256.svg" align="right" width="100">](https://github.com/microsoft/aspire)

<!--lint enable double-link-->

Aspire provides tools, templates, and packages for building observable, production-ready distributed apps. Aspire gives you a unified toolchain: launch and debug your entire app locally with one command, then deploy anywhere—Kubernetes, the cloud, or your own servers—using the same composition.

Inspired by [awesome](https://github.com/sindresorhus/awesome), [awesome-dotnet](https://github.com/quozd/awesome-dotnet), [awesome-dotnet-core](https://github.com/thangchung/awesome-dotnet-core).

Contributions are always welcome! Please take a look at the [contribution guidelines](https://github.com/Odonno/awesome-aspire/blob/main/contributing.md) pages first. We accept proprietary and commercial software too.

Thanks to all [contributors](https://github.com/Odonno/awesome-aspire/graphs/contributors), you're awesome and wouldn't be possible without you! The goal is to build a categorized community-driven collection of very well-known resources.

## Contents

- [General](#general)
- [Integrations](#integrations)
  - [AI](#ai)
  - [Analytics](#analytics)
  - [API & Integration Tooling](#api--integration-tooling)
  - [AWS](#aws)
  - [Azure](#azure)
  - [Caching](#caching)
  - [Database Tooling](#database-tooling)
  - [Databases](#databases)
  - [Deployment](#deployment)
  - [Feature flags](#feature-flags)
  - [Infrastructure](#infrastructure)
  - [Mail](#mail)
  - [Observability](#observability)
  - [ORM](#orm)
  - [Programming languages](#programming-languages)
  - [Queue and Messaging](#queue-and-messaging)
  - [Security & Identity](#security--identity)
  - [Storage](#storage)
  - [Testing](#testing)
  - [Tools](#tools)
- [Sample Projects](#sample-projects)
- [Videos](#videos)
- [Books](#books)
- [Community](#community)

## General

<!--lint disable double-link-->

- [microsoft/aspire](https://github.com/microsoft/aspire) - Main GitHub repository of the Aspire project. <!--lint enable double-link-->
- [Aspire Community Toolkit](https://github.com/CommunityToolkit/Aspire) - A GitHub repository for community contributors to add integrations for Aspire.
- [Aspire Roadmap (2025 → 2026)](https://github.com/microsoft/aspire/discussions/10644) - Roadmap discussion for 2025–2026; directional and subject to change.
- [Welcome to Aspire](https://www.youtube.com/watch?v=UYH97nPLWrM&list=PLdo4fOcmZ0oUfIayQMrRqaSL55Rkck-GD) - A YouTube videos playlist to welcome developers into Aspire.
- [aspire.dev](https://aspire.dev/) - The official website of the Aspire project.
- [Aspire releases](https://github.com/microsoft/aspire/releases) - Official release notes for current and previous Aspire versions.

## Integrations

### AI

- [Microsoft Foundry](https://www.nuget.org/packages/Aspire.Hosting.Foundry) - Provides extension methods and resource definitions for an Aspire AppHost to configure Microsoft Foundry resources.
- [Azure AI Inference](https://www.nuget.org/packages/Aspire.Azure.AI.Extensions.OpenAI) - A client integration for connecting to OpenAI-compatible model endpoints.
- [GitHub Models](https://www.nuget.org/packages/Aspire.Hosting.GitHub.Models/) - The Aspire GitHub Models integration, provides access to various AI models including OpenAI's GPT models, DeepSeek, Microsoft's Phi models, and other leading AI models, all accessible through GitHub's infrastructure.
- [Ollama](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Ollama/) - An Aspire hosting integration leveraging the Ollama container with support for downloading a model on startup, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.OllamaSharp/) integration.
- [Aspire.OpenAI](https://www.nuget.org/packages/Aspire.OpenAI) - A client integration for OpenAI with metrics and telemetry.
- [Open AI](https://www.nuget.org/packages/Aspire.Hosting.OpenAI) - Provides extension methods and resource definitions for a Aspire AppHost to configure OpenAI resources and models.

### Analytics

- [Umami](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Umami) - An Aspire hosting integration for Umami, an open-source web analytics platform.

### API & Integration Tooling

- [Azure API Management](https://www.nuget.org/packages/Aspire.Hosting.Azure.ApiManagement) - Provides resource definitions for an Aspire AppHost to configure Azure API Management services, APIs, backends, policies, and products.
- [Azure Data API Builder](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Azure.DataApiBuilder/) - A hosting integration for Azure Data API Builder.
- [Dapr](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Dapr/) - An Aspire hosting integration for Dapr.
- [MCP Inspector](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.McpInspector/) - An Aspire hosting integration for the Model Context Protocol Inspector.
- [Scalar.Aspire](https://www.nuget.org/packages/Scalar.Aspire) - Automatically discovers Aspire services and creates a unified interactive API reference from their OpenAPI documents.

### AWS

- [Aspire.Hosting.AWS](https://www.nuget.org/packages/Aspire.Hosting.AWS) - Provides extension methods and resources definition for an Aspire AppHost to configure the AWS SDK for .NET and AWS application resources.

### Azure

- [Azure AI OpenAI](https://www.nuget.org/packages/Aspire.Hosting.Azure.CognitiveServices) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure OpenAI, with [client](https://www.nuget.org/packages/Aspire.Azure.AI.Extensions.OpenAI) integration.
- [Azure AI Search](https://www.nuget.org/packages/Aspire.Hosting.Azure.Search) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure AI Search Service, with [client](https://www.nuget.org/packages/Aspire.Azure.Search.Documents) integration.
- [Azure App Configuration](https://www.nuget.org/packages/Aspire.Hosting.Azure.AppConfiguration) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure App Configuration.
- [Azure App Service](https://www.nuget.org/packages/Aspire.Hosting.Azure.AppService) - Provides resource definitions for an Aspire AppHost to configure Azure App Service.
- [Azure Container Apps](https://www.nuget.org/packages/Aspire.Hosting.Azure.AppContainers) - Provides resource definitions for an Aspire AppHost to configure Azure Container Apps.
- [Azure Container Registry](https://www.nuget.org/packages/Aspire.Hosting.Azure.ContainerRegistry) - Provides resource definitions for an Aspire AppHost to configure Azure Container Registry.
- [Azure Cache for Redis](https://www.nuget.org/packages/Aspire.Hosting.Azure.Redis) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Cache for Redis.
- [Azure CosmosDB](https://www.nuget.org/packages/Aspire.Hosting.Azure.CosmosDB) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure CosmosDB, with [client](https://www.nuget.org/packages/Aspire.Microsoft.Azure.Cosmos) integration.
- [Azure Event Hubs](https://www.nuget.org/packages/Aspire.Hosting.Azure.EventHubs) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Event Hubs, with [client](https://www.nuget.org/packages/Aspire.Azure.Messaging.EventHubs) integration.
- [Azure Functions](https://www.nuget.org/packages/Aspire.Hosting.Azure.Functions) - Provides methods to the Aspire hosting model for Azure functions.
- [Azure Key Vault](https://www.nuget.org/packages/Aspire.Hosting.Azure.KeyVault) - Support for Azure Key Vault, a cloud service that provides a secure storage of secrets, such as passwords and database connection strings, with [client](https://www.nuget.org/packages/Aspire.Azure.Security.KeyVault) integration.
- [Azure Operational Insights](https://www.nuget.org/packages/Aspire.Hosting.Azure.OperationalInsights) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Log Analytics.
- [Azure PostgreSQL](https://www.nuget.org/packages/Aspire.Hosting.Azure.PostgreSQL) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Database for PostgreSQL.
- [Azure Service Bus](https://www.nuget.org/packages/Aspire.Hosting.Azure.ServiceBus) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Service Bus, with [client](https://www.nuget.org/packages/Aspire.Azure.Messaging.ServiceBus) integration.
- [Azure SignalR](https://www.nuget.org/packages/Aspire.Hosting.Azure.SignalR) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure SignalR, with [client](https://www.nuget.org/packages/Microsoft.Azure.SignalR) integration.
- [Azure SQL](https://www.nuget.org/packages/Aspire.Hosting.Azure.Sql) - Provides resource definitions for an Aspire AppHost to configure Azure SQL databases.
- [Azure Storage](https://www.nuget.org/packages/Aspire.Hosting.Azure.Storage) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Storage, with [blob client](https://www.nuget.org/packages/Aspire.Azure.Storage.Blobs), [queues client](https://www.nuget.org/packages/Aspire.Azure.Storage.Queues) and [tables client](https://www.nuget.org/packages/Aspire.Azure.Data.Tables) integrations.
- [Azure Virtual Network](https://www.nuget.org/packages/Aspire.Hosting.Azure.Network) - Provides resource definitions for an Aspire AppHost to configure Azure virtual networks.
- [Azure Web PubSub](https://www.nuget.org/packages/Aspire.Hosting.Azure.WebPubSub) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Web PubSub, with [client](https://www.nuget.org/packages/Aspire.Azure.Messaging.WebPubSub) integration.
- [Azure.Dapr.Redis](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Azure.Dapr.Redis/) - An extension for the Dapr hosting integration for using Dapr with Azure Redis cache.

### Caching

- [Aspire.StackExchange.Redis.DistributedCaching](https://www.nuget.org/packages/Aspire.StackExchange.Redis.DistributedCaching) - Registers an IDistributedCache in the DI container that connects to a Redis server.
- [Aspire.StackExchange.Redis.OutputCaching](https://www.nuget.org/packages/Aspire.StackExchange.Redis.OutputCaching) - Registers an ASP.NET Core Output Caching provider backed by a Redis server.
- [Garnet](https://www.nuget.org/packages/Aspire.Hosting.Garnet/) - An Aspire hosting integration for Garnet.
- [Redis](https://www.nuget.org/packages/Aspire.Hosting.Redis/) - An Aspire hosting integration for Redis, with [client](https://www.nuget.org/packages/Aspire.StackExchange.Redis/) integration.
- [Valkey](https://www.nuget.org/packages/Aspire.Hosting.Valkey/) - An Aspire hosting integration for Valkey.

### Database Tooling

- [Adminer](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Adminer/) - An Aspire hosting integration for the Adminer database administration UI.
- [DbGate](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.DbGate/) - An Aspire hosting integration for the DbGate database administration UI.
- [Flyway](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Flyway/) - An Aspire hosting integration for Flyway database migrations.
- [SQL Server Database Projects](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.SqlDatabaseProjects/) - A hosting integration for SQL Server Database Projects.

### Databases

- [Apache Solr](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Solr/) - An Aspire hosting integration for Apache Solr.
- [ClickHouse](https://www.nuget.org/packages/Aspire.Hosting.ClickHouse/) - Provides extension methods and resource definitions for an Aspire AppHost to configure ClickHouse resources.
- [Elasticsearch](https://www.nuget.org/packages/Aspire.Hosting.Elasticsearch/) - An Aspire hosting integration for Elasticsearch, with [client](https://www.nuget.org/packages/Aspire.Elastic.Clients.Elasticsearch/) integration.
- [KurrentDB](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.KurrentDB/) - An Aspire hosting integration leveraging the KurrentDB container, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.KurrentDB/) integration.
- [Meilisearch](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Meilisearch/) - An Aspire hosting integration leveraging the Meilisearch container, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.Meilisearch/) integration.
- [Milvus](https://www.nuget.org/packages/Aspire.Hosting.Milvus/) - An Aspire hosting integration for Milvus, with [client](https://www.nuget.org/packages/Aspire.Milvus.Client/) integration.
- [MongoDB](https://www.nuget.org/packages/Aspire.Hosting.MongoDB/) - An Aspire hosting integration for MongoDB, with [client](https://www.nuget.org/packages/Aspire.MongoDB.Driver/) integration.
- [MongoDB extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.MongoDB.Extensions/) - An integration that contains some additional extensions for hosting MongoDB container.
- [MySQL](https://www.nuget.org/packages/Aspire.Hosting.MySql/) - An Aspire hosting integration for MySQL, with [client](https://www.nuget.org/packages/Aspire.MySqlConnector/) integration.
- [MySQL extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.MySql.Extensions/) - An integration that contains some additional extensions for hosting MySQL container.
- [Oracle](https://www.nuget.org/packages/Aspire.Hosting.Oracle/) - An Aspire hosting integration for Oracle.
- [PostgreSQL](https://www.nuget.org/packages/Aspire.Hosting.PostgreSQL/) - An Aspire hosting integration for PostgreSQL, with [client](https://www.nuget.org/packages/Aspire.Npgsql/) integration.
- [PostgreSQL extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.PostgreSQL.Extensions/) - An integration that contains some additional extensions for hosting PostgreSQL container.
- [Qdrant](https://www.nuget.org/packages/Aspire.Hosting.Qdrant/) - An Aspire hosting integration for Qdrant, with [client](https://www.nuget.org/packages/Aspire.Qdrant.Client/) integration.
- [RavenDB](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.RavenDB/) - An Aspire integration leveraging the RavenDB container, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.RavenDB.Client/) integration.
- [Redis extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Redis.Extensions/) - An integration that contains some additional extensions for hosting Redis container.
- [SQL Server](https://www.nuget.org/packages/Aspire.Hosting.SqlServer/) - An Aspire hosting integration for SQL Server, with [client](https://www.nuget.org/packages/Aspire.Microsoft.Data.SqlClient/) integration.
- [SQL Server extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.SqlServer.Extensions/) - An integration that contains some additional extensions for hosting SqlServer container.
- [SQLite](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Sqlite/) - An Aspire hosting integration to setup a SQLite database with optional SQLite Web as a dev UI, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.Microsoft.Data.Sqlite/) integration.
- [SurrealDB](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.SurrealDb/) - An Aspire hosting integration leveraging the SurrealDB container, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.SurrealDb/) integration.

### Deployment

- [Caravana](https://www.nuget.org/packages/CosmicChimps.Aspire.Hosting.Caravana/) - Deploys an Aspire AppHost to [Caravana](https://github.com/Cosmic-Chimps/caravana), a self-hosted PaaS on Nomad, with `aspire deploy`: as one app or one app per resource, with secrets, volumes, domains, health checks and backups.
- [Dokploy](https://www.nuget.org/packages/CosmicChimps.Aspire.Hosting.Dokploy/) - Deploys an Aspire app to a self-hosted Dokploy with `aspire deploy`, creating each service as a Dokploy application or managed database (PostgreSQL, Redis, MySQL, MariaDB, MongoDB).

### Feature flags

- [flagd](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Flagd/) - An Aspire hosting integration for flagd, a feature flag evaluation engine that provides a ready-made, open source, OpenFeature-compliant feature flag backend system.
- [Go Feature Flag](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.GoFeatureFlag/) - An Aspire hosting integration leveraging the GoFeatureFlag container, with [client](https://www.nuget.org/packages/CommunityToolkit.Aspire.GoFeatureFlag/) integration.

### Infrastructure

- [Browsers](https://www.nuget.org/packages/Aspire.Hosting.Browsers) - Browser support for Aspire hosting.
- [Docker](https://www.nuget.org/packages/Aspire.Hosting.Docker/) - Provides publishing extensions to Aspire for Docker Compose.
- [Floci](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Floci/) - An Aspire hosting integration for emulating AWS, Azure, and GCP services locally.
- [Kind](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Kind/) - An Aspire hosting integration for running Kubernetes clusters in Docker.
- [K3s](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.K3s/) - An Aspire hosting integration for lightweight Kubernetes clusters.
- [Kubernetes](https://www.nuget.org/packages/Aspire.Hosting.Kubernetes/) - Provides publishing support for deploying Aspire applications to Kubernetes.
- [Azure Kubernetes Service (AKS)](https://www.nuget.org/packages/Aspire.Hosting.Azure.Kubernetes/) - Provides resource definitions for configuring Azure Kubernetes Service clusters.

### Mail

- [Listmonk](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Listmonk) - An Aspire hosting integration for Listmonk.
- [MailPit](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.MailPit/) - An Aspire integration leveraging the MailPit container.
- [Papercut SMTP](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.PapercutSmtp) - An Aspire component leveraging Papercut SMTP container.
- [Posta](https://www.nuget.org/packages/CommunityToolkit.Aspire.Posta) - An Aspire client integration for the Posta email delivery platform.

### Observability

- [Azure Application Insights](https://www.nuget.org/packages/Aspire.Hosting.Azure.ApplicationInsights) - Provides extension methods and resource definitions for an Aspire AppHost to configure Azure Application Insights.
- [OpenTelemetry Collector](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.OpenTelemetryCollector/) - An Aspire hosting integration for the OpenTelemetry Collector.
- [Seq](https://www.nuget.org/packages/Aspire.Hosting.Seq/) - An Aspire hosting integration for Seq, with [client](https://www.nuget.org/packages/Aspire.Seq/) integration.

### ORM

- [Aspire.Microsoft.EntityFrameworkCore.Cosmos](https://www.nuget.org/packages/Aspire.Microsoft.EntityFrameworkCore.Cosmos) - Registers EntityFrameworkCore DbContext in the DI container for connecting to Azure Cosmos DB.
- [Aspire.Microsoft.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Aspire.Microsoft.EntityFrameworkCore.SqlServer) - Registers EntityFrameworkCore DbContext service for connecting Azure SQL, MS SQL server database.
- [Aspire.Npgsql.EntityFrameworkCore.PostgreSQL](https://www.nuget.org/packages/Aspire.Npgsql.EntityFrameworkCore.PostgreSQL) - Registers EntityFrameworkCore DbContext in the DI container for connecting PostgreSQL database.
- [Aspire.Azure.Npgsql.EntityFrameworkCore.PostgreSQL](https://www.nuget.org/packages/Aspire.Azure.Npgsql.EntityFrameworkCore.PostgreSQL) - Registers EntityFrameworkCore DbContext in the DI container for connecting to PostgreSQL and Azure Database for PostgreSQL.
- [Aspire.Oracle.EntityFrameworkCore](https://www.nuget.org/packages/Aspire.Oracle.EntityFrameworkCore) - Registers EntityFrameworkCore DbContext service for connecting Oracle database.
- [Aspire.Pomelo.EntityFrameworkCore.MySql](https://www.nuget.org/packages/Aspire.Pomelo.EntityFrameworkCore.MySql) - Registers EntityFrameworkCore DbContext in the DI container for connecting MySQL database.
- [Microsoft.EntityFrameworkCore.Sqlite](https://www.nuget.org/packages/CommunityToolkit.Aspire.Microsoft.EntityFrameworkCore.Sqlite/) - An Aspire client integration for the Microsoft.EntityFrameworkCore.Sqlite NuGet package.

### Programming languages

- [.NET](https://www.nuget.org/packages/Aspire.Hosting.Dotnet) - A hosting integration for C# and .NET applications.
- [Blazor](https://www.nuget.org/packages/Aspire.Hosting.Blazor) - WebAssembly hosting support for Blazor applications.
- [Dart](https://www.nuget.org/packages/DebuggingMadeJoyful.Aspire.Hosting.Dart) - A hosting integration for Flutter and Dart applications.
- [Deno](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Deno) - A hosting integration for the Deno apps.
- [Go](https://www.nuget.org/packages/Aspire.Hosting.Go) - A hosting integration for Go applications.
- [Java](https://www.nuget.org/packages/Aspire.Hosting.Java) - An integration for running Java code in Aspire either using the local JDK or using a container.
- [JavaScript](https://www.nuget.org/packages/Aspire.Hosting.JavaScript) - Provides extension methods and resource definitions for an Aspire AppHost to configure JavaScript and TypeScript applications, including Node.js, Vite, Next.js, and Bun.
- [JavaScript extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.JavaScript.Extensions) - Additional extensions for running Nx, Turborepo and Vite+ monorepo applications.
- [.NET MAUI](https://www.nuget.org/packages/Aspire.Hosting.Maui) - Hosting support for locally developing mobile and desktop applications with Aspire.
- [Perl](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Perl) - A hosting integration for Perl applications.
- [Python](https://www.nuget.org/packages/Aspire.Hosting.Python) - Support of Python for Aspire.
- [Rust](https://www.nuget.org/packages/Aspire.Hosting.Rust) - A hosting integration for Rust applications.

### Queue and Messaging

- [ActiveMQ](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.ActiveMQ/) - An Aspire hosting integration leveraging the ActiveMQ container.
- [Kafka](https://www.nuget.org/packages/Aspire.Hosting.Kafka/) - An Aspire hosting integration for Apache Kafka, with [client](https://www.nuget.org/packages/Aspire.Confluent.Kafka/) integration.
- [LavinMQ](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.LavinMQ/) - An Aspire hosting integration for LavinMQ.
- [Mosquitto](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Mosquitto/) - An Aspire hosting integration for the Mosquitto MQTT broker.
- [NATS](https://www.nuget.org/packages/Aspire.Hosting.Nats/) - An Aspire hosting integration for the NATS container, with [client](https://www.nuget.org/packages/Aspire.NATS.Net/) integration.
- [RabbitMQ](https://www.nuget.org/packages/Aspire.Hosting.RabbitMQ/) - An Aspire hosting integration for RabbitMQ, with [client](https://www.nuget.org/packages/Aspire.RabbitMQ.Client/) integration.
- [Redpanda](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.RedPanda/) - An Aspire hosting integration for Redpanda, a Kafka-compatible streaming platform.

### Security & Identity

- [Bitwarden Secrets Manager](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Bitwarden.SecretManager/) - An Aspire hosting integration for Bitwarden Secrets Manager.
- [Keycloak](https://www.nuget.org/packages/Aspire.Hosting.Keycloak) - The Aspire Keycloak integration enables you to connect to existing Keycloak instances or create new instances, with [client](https://www.nuget.org/packages/Aspire.Keycloak.Authentication/) integration.
- [Logto](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Logto/) - An Aspire hosting integration for Logto identity and access management.
- [Microsoft Entra ID](https://www.nuget.org/packages/Aspire.Hosting.Azure.EntraId/) - An Aspire hosting integration for configuring Microsoft Entra ID app registrations and related resources.
- [ZITADEL](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Zitadel/) - An Aspire hosting integration for ZITADEL identity and access management.

### Storage

- [RustFS](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.RustFs/) - An Aspire hosting integration for the RustFS S3-compatible object store.

### Testing

- [Aspire.Hosting.Testing](https://www.nuget.org/packages/Aspire.Hosting.Testing) - Testing support for the Aspire application model.
- [k6](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.k6/) - An Aspire integration leveraging the Grafana k6 container.
- [Microcks](https://www.nuget.org/packages/Microcks.Aspire) - An Aspire extension that enables hosting Microcks as a service, managing mocks for dependencies and contract-testing of your API endpoints.
- [MockServer.Aspire.Hosting](https://www.nuget.org/packages/MockServer.Aspire.Hosting) - API mocking support for .NET Aspire using MockServer.
- [TUnit.Aspire](https://www.nuget.org/packages/TUnit.Aspire) - Aspire integration for the TUnit testing framework.
- [WireMock](https://www.nuget.org/packages/WireMock.Net.Aspire) - Lightweight Http Mocking Server for .NET, inspired by WireMock.org (from the Java landscape).

### Tools

- [DevTunnels](https://www.nuget.org/packages/Aspire.Hosting.DevTunnels/) - Provides extension methods and resource definitions for an Aspire AppHost to expose local application endpoints publicly via a secure dev tunnel.
- [ngrok](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Ngrok/) - Provides extension methods and resource definitions for an Aspire AppHost to configure a ngrok container.
- [Orleans](https://www.nuget.org/packages/Aspire.Hosting.Orleans) - Provides extension methods and resource definitions for an Aspire AppHost to configure an Orleans cluster.
- [YARP](https://www.nuget.org/packages/Aspire.Hosting.Yarp/) - The Aspire YARP integration enables you to create containerized YARP reverse proxy instances with programmatic configuration or external configuration files.

## Sample Projects

- [aspire-samples](https://github.com/microsoft/aspire-samples) - Official repository of samples for Aspire.
- [eShop](https://github.com/dotnet/eShop) - An official repository that demonstrates a complete .NET application implementing an eCommerce site.
- [net-aspire-app](https://github.com/leventozz/net-aspire-app) - A basic project with a web frontend, a .NET Core Web API and a Redis cache.
- [PizzaShop](https://github.com/iancooper/PizzaShop) - An example of a messaging pipeline, using Azure Service Bus and Kafka.
- [Aspire AI Chat](https://github.com/davidfowl/aspire-ai-chat-demo) - A full-stack chat sample that combines modern technologies to deliver a ChatGPT-like experience.
- [Url Shortener API](https://github.com/poorna-soysa/url-shortener-app) - This repository showcases a sample API built with .NET 9 that demonstrates the integration of Aspire orchestration. The application utilizes PostgreSQL as database, and Redis for caching.
- [ZYC.Framework](https://github.com/ZiYuCai1984/ZYC.Framework) - A modular WPF desktop framework that runs an Aspire AppHost inside the app, lets modules add resources such as sidecar processes, and shows the dashboard in a tab.

## Videos

- [Aspire channel](https://www.youtube.com/@aspiredotdev) - The official YouTube channel for Aspire.
- [.NET Aspire for Beginners - Full Series (2024)](https://www.youtube.com/watch?v=4ixWtXK7KzY) - A 1h30 introductory series published in November 2024; some details may reflect older Aspire versions.
- [Aspire Playlist](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oWTWWbWXqhn2w8NM3sQ_qDz) - A YouTube Playlist that contains dozens of videos regarding Aspire.
- [AspiriFridays](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oUaQPBuCHVscl4OC7E6EMTn) - A YouTube Playlist that contains videos of projects converted to Aspire, on fridays.
- [Custom Tracing with Aspire](https://www.youtube.com/watch?v=vnQg0I5PAUA) - This video talk about adding custom tracing to your application and how it appears on the Aspire dashboard.
- [Custom Metrics with Aspire](https://www.youtube.com/watch?v=mwxJBv0kmcg) - This video talk about adding custom metrics to your application to measure the performance of a feature.
- [Adding Custom Health Checks with Aspire](https://www.youtube.com/watch?v=HuogJghWBks) - This video talk about adding custom health checks and the HealthChecks UI to your application.
- [Adding Custom Commands to the Dashboard](https://www.youtube.com/watch?v=idXn50wKqhY) - This video demonstrates how to add custom commands that allow you to perform tasks directly from the Aspire dashboard.
- [How to run a custom container images in Aspire projects](https://www.youtube.com/watch?v=-6-g5gIWP60) - In this video, Jeff Fritz shows you how to add a container, ANY container, to your application.
- [Aspire - Project Names and Constants](https://www.youtube.com/watch?v=Jt39GzYCRgo) - In this video, Jeff Fritz shows you how to customize how we name projects and reference them throughout the Aspire system.
- [End-to-end integration testing with Aspire (2024)](https://www.youtube.com/watch?v=bPIu6PZW41Q) - A September 2024 walkthrough of Aspire testing features; some details may reflect older Aspire versions.
- [.NET Aspire 9.4 features](https://www.youtube.com/watch?v=9ODsNkpyVDM) - A tour of features introduced in Aspire 9.4.

## Books

- [Pragmatic Microservices with C# and Azure: Build, deploy, and scale microservices efficiently to meet modern software demands](https://www.packtpub.com/en-us/product/pragmatic-microservices-with-c-and-azure-9781835088296) - This book from [Christian Nagel](https://www.linkedin.com/in/cnagel/) is the first book introducing Aspire.

## Community

- [Discord](https://aka.ms/aspire-discord) - The official Aspire Discord server.
