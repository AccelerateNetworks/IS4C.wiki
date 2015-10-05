This page includes brainstorming about how best to structure data across multiple stores. The single guiding principle here is probably **distributed writes are really, really hard**.

### Idea One: Using nothing but SQL
[[images/data-arch.png]]
In this structure, writes simply are not distributed. One database is designated the master and all writes are sent to that database. As many slave nodes as are necessary may be added at any location to handle read queries. At least one slave node per location is necessary to avoid complete outages during cross-site connectivity failure.

Pros:
* ACID. Data cannot diverge. The master database is always correct.
* No new services to learn and maintain.
* Easy to understand and reason about

Cons:
* Not partition tolerant. Losing connection to the master database means no writes.
* Developers must consciously choose read and write database connections at the application level.
  * Throwing everything at the master database would work albeit with some performance penalty
  * Microservices in front of tables/entities could shield developers from this decision making but such services don't exist currently and would take a while to build.

[[images/data-arch-2.png]]
In this structure, each store has its own read/write database. Write operations are published to a message queue. Other stores subscribe to the message queue and on receiving a message perform the corresponding write on their own database. A GUID/UUID column would be added to every table to ensure the publisher and subscriber(s) are manipulating the same record.

Pros
* Partition tolerant. Losing connection to the queue does not inhibit local operations.
* Auditable by GUID/UUID. Discrepancies can exist but are easily discovered.
* Probably more transparent to developers. Publishing could happen automatically in many cases.

Cons
* No concurrency controls. Near-simultaneous writes from multiple locations have unpredictable results.
  * INSERT-only tables would be immune from this effect. Transaction-logging tables should definitely carry that restriction.
  * Hard to say what the real world impact is. My hunch is it's fairly minor.
* No canonically correct data. Discrepancies must be resolved manually.
* Message queue itself and/or subscriber services introduce additional failure points 