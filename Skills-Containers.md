<a name="main-content"></a>




Container engineering

# Docker and Podman

Containerized development, application packaging, and repeatable validation environments.

## On this page

- [Development Environments](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-Containers#user-content-development)
- [Application Packaging](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-Containers#user-content-packaging)
- [Container-Backed Testing](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-Containers#user-content-validation)
- [Runtime and Resource Ownership](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-Containers#user-content-lifecycle)

<a name="development"></a>



## Development Environments

I use Docker and Podman in shared developer tooling for containerized local environments. Dev Containers, Compose services, and PowerShell/Bash launchers bring application dependencies and setup conventions into repeatable workflows.

The developer toolbox includes local SQL Server, PostgreSQL, Redis, Cosmos DB and DynamoDB emulators, Azure Storage and Service Bus emulators, WireMock, smtp4dev, and Seq. These resources support database work, integration testing, API mocking, email capture, and diagnostics.

<a name="packaging"></a>



## Application Packaging

My application foundations include container packaging for .NET and Node.js/Next.js applications. The marketing starter provides runtime-only non-root images, while this portfolio uses a multi-stage Dockerfile to restore, build, publish, and package its ASP.NET Core application.

I connect image packaging with build and delivery templates so application artifacts can be prepared consistently for their intended environment.

<a name="validation"></a>



## Container-Backed Testing

As the primary developer of a reusable QA automation framework, I built container-backed validation infrastructure with Testcontainers, dependency-aware startup, dynamic endpoints, isolated resources, and diagnostic evidence.

The framework's validation environments bring together applications, data services, browser execution, API mocks, and OAuth/OpenID Connect reference flows. Resource owners retain cleanup responsibility until tests and diagnostics have finished.

<a name="lifecycle"></a>



## Runtime and Resource Ownership

My tooling supports Docker/Podman runtime selection, guarded startup and teardown, and shared services with defined ownership. Test-owned resources can remain isolated while ready shared development services are reused where appropriate.

[Developer enablement](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-DeveloperEnablement) · · [QA framework development](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-QA) · · [Delivery and DevOps](https://github.com/MCLifeLeader/ePortfolio/wiki/Skills-DevOps)

## Skills and technologies

- Docker / Podman
- Compose service orchestration
- Dev Containers
- Multi-stage Docker builds
- Runtime-only non-root images
- Testcontainers
- Isolated validation environments
- PowerShell / Bash automation
- Resource lifecycles and cleanup

---

[View this page on the website](https://mbcarey.com/Skills/Containers) · [Portfolio home](https://github.com/MCLifeLeader/ePortfolio/wiki/Home)
