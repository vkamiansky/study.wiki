Чтение по теме:
* [Domain-Driven-Design - Introduction](https://www.codeproject.com/Articles/339725/Domain-Driven-Design-Clear-Your-Concepts-Before-Yo)
* [Implementation of aggregate pattern](https://lostechies.com/gabrielschenker/2015/05/25/ddd-the-aggregate)

Core elements of event sourcing in touch with CQRS:
* Whenever the state of an aggregate instance changes, the  
instance raises an event that fully describes the state change. 
* The system persists these events in an event store. 
* An aggregate can rebuild its state by replaying its past stream of  
events. 
* Other aggregates and process managers (possibly in different  
bounded contexts) can subscribe to these events.