![image](https://user-images.githubusercontent.com/658791/209478038-d0f6ab77-b73a-44d8-ad1b-86616e2a9934.png)

- This new long version of 1983 paper suggests the goals you might have for your system -- Simple, Timely, Efficient, Adaptable, Dependable, Yummy (STEADY) -- and techniques for achieving them -- Approximate, Incremental, Divide & Conquer (AID). It also gives some principles for system design that are more than just hints, and many examples of how to apply the ideas. -- https://arxiv.org/abs/2011.02455

## 1. Domain - Business, Differentiation, focusing on important things!

![Stop focusing on not important things!](https://user-images.githubusercontent.com/658791/175208614-313b18e7-09ca-4ca6-93c8-68705aad613f.jpeg)

> It seems unlikely that using COTS (commercial off-the-shelf software packages) for your core domain (your competitive advantage) makes any sense. That's something you need to be build. Don't be scared to write software. You can do it!
> Just build it! -- https://twitter.com/crichardson/status/1422967303885389824

Domain-Driven Design: https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf

- https://speakerdeck.com/hofstef/collaborative-modeling-patterns-and-principles

- https://speakerdeck.com/matthewskelton/independent-service-heuristics-a-rapid-business-friendly-approach-to-flow-oriented-boundaries-ddd-eu-matthew-skelton-and-nick-tune

- https://www.susannekaiser.net/

![image](https://user-images.githubusercontent.com/658791/177015656-d12e605c-e24c-4e34-9163-c4f1d8ad5f77.png)

- https://blog.pragmaticengineer.com/rfcs-and-design-docs/

## 2. Bridging - Model & Code 

<img width="963" alt="Anticorruption Layer" src="https://user-images.githubusercontent.com/658791/183304384-bacb4659-67e6-46a8-a43f-3eb99475911f.png">

- Real World Schemas:
  - [GraphQL Schema - Openship](https://studio-nv.pages.dev/?schema=a0276051205eb371a12e472d2be820a3)
  
  - [GraphQL Schemas - FedEx, GitHub, Shopify, Twilio](https://github.com/steprz/stepzen-schemas)
  - [GraphQL Schema - Commercetools](https://github.com/commercetools/commercetools-api-reference/blob/main/api-specs/graphql/schema.sdl)
  - [GraphQL Syntax Used for a Novel Approach to Schema Validation and Code Generation](https://www.infoq.com/news/2022/05/graphql-schema-validation/)
  
   - [Collection of high quality JSON Schemas for popular APIs like Stripe, Shopify, and more](https://github.com/Stedi/registry) / https://www.stedi.com/registry/json-schemas

  - [Database Schemas - Jira, GitLab, Sonarqube](https://github.com/prisma/database-schema-examples)
  
  - [Internal Tools - A simple message board for your organization or project](https://github.com/planetscale/beam/blob/main/prisma/schema.prisma)

--
- Open Software Design: https://opensoftwaredesign.com

> For any decision with a blast radius of >1 group.
> 
> "My usual beef with reference architectures is that they launder the creators' assumptions into "best practices" without helping you put your own needs in context. Turns out there's a cheat code to get past this problem, and the team that built "Emblem Giving" found it:"
>
https://twitter.com/forrestbrazeal/status/1593354888821592066

> "So how do we architect mechanistic systems that fit elegantly into the organic substrate of our imperfect world?"

https://medium.com/@kris-nova/organic-and-mechanistic-systems-e576ac470845

> Architecture ‘will be in a perpetual “in progress” state’
>
> Modern #softwarearchitecture is explicitly as much about time as it is about the state of the system:
>
> * “this lib will become a separate service when the load exceeds that threshold”
> * “this CRUD module will be refactored into an Hexagonal Architecture when it grows more complex”
> * “we’ll replace this SaaS service by an in-house one when our needs get more sophisticated”
> * “we’ll split this Bounded Context into two when the corresponding team has grown beyond 9 members”
> Modern #softwarearchitecture is explicitly about time, it’s dynamic. It’s about evolution, options or irreversible decisions.
>
> It’s no more about detailed target architecture diagrams!
