# Events

* An **Event** represents an action that has completed.
* Always use verbs in the past tense: for example **SeatReserved**.
* Events are raised from within an aggregate, often as a consequence of a 
  command. For example: the command **UpdateAddress** may result in an 
  event **AddressUpdated**. 
* We talk about events being **Published**; there may be multiple subscribers to an event.
* Events may be handled by subscribers within the same [[Bounded 
  context|glos-bounded-context]], or by another bounded context. If they 
  are handled by another bounded context then there must be some mechanism 
  (such as an event bus) to transport the event. The event will also need 
  to pass through an [[Anti corruption layer|glos-anti-corruption-layer]]. 
* Event subscribers may be [[Aggregates|glos-aggregate]] or [[Sagas|glos-saga]].
* In the [[Event sourcing|glos-event-sourcing]] approach, events are 
  captured and stored. By replaying the stored events, the state of an 
  aggregate can be recreated. 
* When implementing the CQRS pattern, events _may_ be used as the 
  mechanism for synchronizing the read-side with the write-side. The 
  read-side is a subscriber to the events raised on the write-side. 
* Events break down to individual use cases. We do not ever want to create a generic event. _Was this a takeaway from previous discussion? I believe that there was discussion that individual vs. generic events was a matter of intended use? Josh_

## Comments
_I think the example of **UpdateAdress** might be a bit to CRUDish; maybe **CorrectAdressTypo** and **AdressTypoCorrected** might suit this situation better ? (i.e. declaring intent) - Tom Janssens_

_should there be guidance around avoiding circular chains of events? Josh_