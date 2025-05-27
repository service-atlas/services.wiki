## Service
A service is a distinct component of a larger platform. It can be a database, microservice, etc. One of the key characteristics of a service is it is independently deployable. Services can have types based on however you wish to structure your services. Example types can be `app` or `database`.

## Dependency
If one service is making direct calls to another, then it is said to be dependent on the other service. Mapping service dependencies is one of the key features of this API. You can specify service dependencies and optionally set a minimum version required for the dependency.