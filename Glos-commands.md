# Commands


* **Commands** are imperatives (e.g. BookSeats); they are requests for 
  the system to perform a task or action. For example, "book two places on 
  conference X" or "allocate speaker Y to room Z."
* The goal of a Command is to mutate the state of an application in some way to a new, different state.
* Typically, commands result in an [[Events|glos-events]] being raised.
* Commands are usually processed just once, by a single recipient.
* Commands are one-way and can be delivered asynchronously.
* Commands can be created by a client (for example the UI), and 
  dispatched by a [[Command handler|glos-command-handler]] to the correct 
  [[Aggregate|glos-aggregate]] in the domain.
* Commands can be created by a [[Saga|glos-saga]], and 
  dispatched by a [[Command handler|glos-command-handler]] to the correct 
  [[Aggregate|glos-aggregate]] in the domain.
* _Can an aggregate create and send a command?_
* _Is a command a DTO?_
* _A valid command which, for some reason does not result in a mutated state should produce either one of two things: a) raise an appropriate [[Event|glos-event]]  - e.g. BookingFailedDueToNoCapacity. Non-[[Event Store|glos-event-store]] systems would take a similar flow dictated by business requirements), or b) signal creation/create a different command representing an alternative business process flow that handles the specific condition encountered with the command. *NB: this raises the point of how a command should specify its alternate processes*_

## Comments about failure and commands

_I think that in MOST circumstances (if not all), the command should succeed (and that makes the async story WAY easier and practical). You can validate against the read model before submitting a command, and this way being almost certain that it will succeed.  
- Julian Dominguez_

_When a user issues a Command, it’ll give the best user experience if it rarely fails. However, from an architectural/implementation point of view, Commands will fail once in a while, and the application should be able to handle that.  
- Mark Seeman_

_True, a race condition can (and will) happen between the read model check and the command handling in an async system.  
But it doesn’t necessarly mean that the command will fail. It will just have a different output.  
At amazon, if you request a product that is not available any more, they’ll send you a mail to say that the delay will be longer than expected, and that you may cancel the command.   
But it will not be a failure, it will be specific business handling.  
- Jérémie Chassaing <http://thinkbeforecoding.com/post/2009/12/10/Business-Errors-are-Just-Ordinary-Events>_