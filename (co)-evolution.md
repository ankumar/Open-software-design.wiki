## 1. RFC - Languages, SDK's, Libraries & Frameworks

> I'm rooting for .NET 6 as it maybe our best shot at enabling a large part of the developer community to experience the benefits of application portability and open platforms. --https://twitter.com/kelseyhightower/status/1427686393099128833

* [The RedMonk Programming Language Rankings: January 2021](https://redmonk.com/sogrady/2021/03/01/language-rankings-1-21/)
1 JavaScript
2 Python
3 Java
4 PHP
5 C#
5 C++
5 CSS
8 TypeScript
9 Ruby
10 C
11 Swift
12 R
13 Objective-C
14 Shell
14 Scala
16 Go
17 PowerShell
18 Kotlin
19 Rust
19 Perl

* https://octoverse.github.com/ 
1 JavaScript
2 Python
3 Java
4 TypeScript
5 C#
6 PHP
7 C++
8 C
9 Shell
10 Ruby
 
* SDK's, Libraries & Frameworks:
1. JavaScript/TypeScript:
2. Python:
3. Java: 
Spring - https://spring.io/blog/2021/03/11/announcing-spring-native-beta 
4. C#:
5. Go:
https://cacm.acm.org/magazines/2022/5/260357-the-go-programming-language-and-environment/fulltext
6. Rust:

* Front end
  - Checkout & Payments - https://github.com/stripe/stripe-demo-connect-roastery-saas-platform
  - Signup & Payments - https://github.com/saasform/saasform
  - API - https://github.com/saasify-sh/saasify
 
* Back end
  - **Finance** - </>

  - **Health** - http://hl7.org/fhir/ 
    - https://github.com/microsoft/fhir-server
    - https://github.com/google/fhir

  - **Things** - **there aren't any widely adopted standard**
    - [Digital Twin](https://www.digitaltwinconsortium.org/initiatives/the-definition-of-a-digital-twin.htm)
      - https://www.eclipse.org/ditto/index.html 
    - [A uniform metadata schema for Buildings](https://brickschema.org/) 
      - https://github.com/Azure/opendigitaltwins-building
    - https://www.fiware.org/developers/smart-data-models/ (https://smartdatamodels.org/index.php/new-incubated-data-models/) 
      - https://github.com/FIWARE
 
  - **Code Generators** 
    - Next-Gen ORM  - https://www.prisma.io/
    - High Code Framework based on CUE - https://www.hofstadter.io/

## 2. RFC - Infrastructure/Platform

* RFC - Domain Registrar vendors and policies

* RFC - DNS Zone management vendors and policies

* RFC - DevOps Process Universal Developer/Engineer access

* RFC - Queueing & Databases
[DB-Engines Ranking](https://db-engines.com/en/ranking)
[Database Tech Talks](https://db.cs.cmu.edu/seminar2020/)
1. Kafka
2. Redis
3. Cassandra
4. PostgreSQL
5. Time Series

:heart: https://backstage.io/ Developer Templates, **Mapping to Context specific:**
1. Application Development - Build an ecosystem, not a wilderness
2. Software Templates - Standards can set you free
3. Tech Docs - Easy to Write, Maintain, Find & Use
4. Infrastructure - Manage your services, not clusters

## 3. RFC - Observability

“Observability is a measure of how well internal states of a system can be inferred from knowledge of its external outputs”. Kalman, 1960. Source: https://twitter.com/adrianco

[Observability — A 3-Year Retrospective](https://thenewstack.io/observability-a-3-year-retrospective/)

### OpenTelemetry - Languages, SDK's, Libraries & Frameworks

* Observability Framework - https://opentelemetry.io/

1 .NET

https://www.softwarepark.cc/blog/2021/1/29/tracing-io-in-net-core

## Architecture Decision Records (ADRs)

1. Model-Based Development

> It seems unlikely that using COTS for your core domain (your competitive advantage) makes any sense. That's something you need to be build. Don't be scared to write software. You can do it!
> Just build it! -- https://twitter.com/crichardson/status/1422967303885389824

  - **Domain-Driven Design** - [Collaborative Modelling](https://github.com/ddd-crew/free-ddd-learning-resources#collaborative-modelling)
  - **“4+1”** - [The “4+1” View Model of Software Architecture](https://www.cs.ubc.ca/~gregor/teaching/papers/4+1view-architecture.pdf)

[2. Visualizing technology choices - Tech Radar](https://github.com/backstage/backstage/tree/master/plugins/tech-radar)
  - **Radars** - [Upmo](https://upmo.com/dev/radar/) | [Wayfair](https://storage.googleapis.com/wf-techradar-prod/index.html) | [Zalando](https://opensource.zalando.com/tech-radar/) | [CNCF](https://radar.cncf.io/)
  - **Next** - https://octo.github.com/

[3. Process - Decision Records](https://upmo.com/dev/decisions/)
  - **Architecture** - [Architecture Kata](https://github.com/team7katas/sysopsquad)
    - Modeling & Communicating using C4 Model - [UK GOV, Her Majesty's Prisons & Probation Service (HMPPS)](https://github.com/ministryofjustice/hmpps-architecture-as-code)
  - **Tech Stack** - [Shopify Tech Stack](https://stackshare.io/shopify/shopify)
    - **Lists** - [Founders Checklist / Startup Stack](https://www.notion.so/Founders-Checklist-Startup-Stack-f24d0601ffc04abfb6b5faf86098371c) / [AfterShip Ltd. - List of SaaS that we are using](https://github.com/AfterShip/SaaS) ...
 
  - **Software Bill Of Materials(SBOM)** - https://chainguard.dev/posts/2021-10-07-introducing-chainguard
    - https://security.googleblog.com/2021/10/introducing-secure-open-source-pilot.html