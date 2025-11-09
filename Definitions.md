## Service
A service is a distinct component of a larger platform. It can be a database, microservice, etc. One of the key characteristics of a service is it is independently deployable. Services can have types based on however you wish to structure your services. Example types can be `app` or `database`.

## Dependency
If one service is making direct calls to another, then it is said to be dependent on the other service. Mapping service dependencies is one of the key features of this API. You can specify service dependencies and optionally set a minimum version required for the dependency.

## Debt
A debt is a technical debt item. In this api, it is also categorized as shown below. Debt adds to the risk of a service, i.e. services with more debt are inherently have more risk when attempting to change or deploy them.

### Debt Types
| Type           | Notes                                                         |
|----------------|---------------------------------------------------------------|
| code           | code smells or localized poor code quality                    |
| documentation  | lack of documentation about app purpose, how tos, etc         |
| testing        | lack of types of testing                                      |
| architecture   | issues with design choices that affect the entire application |
| infrastructure | issues with the infrastructure stack the app runs on          |
| security       | security issues, such as using packages past EOL              |

### Debt Statuses
| Status      | Notes                                  |
|-------------|----------------------------------------|
| pending     | a new debt item                        |
| in_progress | actively being worked on               |
| remediated  | a debt item that is no longer an issue |

## Team
A team is a collection of engineers who are responsible for the ongoing development, maintenance, and up time of a service. 

Currently teams only have a name and id. 