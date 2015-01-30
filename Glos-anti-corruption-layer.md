# Anti-corruption Layer

A term taken from Eric Evans' DDD book.

_A service has an public edge implemented via some form of gateway. If a service wants to talk to another service it talks to the public edge via its gateway. The gateway implementation makes sure incoming events are 'sane' and submitted by an authorized party and calls the shots on whether they are interesting to handle.  
- Clemens Vasters_