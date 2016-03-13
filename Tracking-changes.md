# Tracking changes

A syncer needs to track changes in order to know what was changed on either
side and propagate them on the other side. E.g.:
- new mail arrived;
- new flag added.

In order to know what was changed, offlineimap makes a 3-way merge from
- the current left state;
- the current right state;
- the latest sync state.

In imapfw, this is the role of the "state" backend to provide the "latest sync
state" information which is called "local cache" in offlineimap.

In imapfw we intend to support more than one state backend. For example,
the offlineimap action requires handling the legacy sqlite database. Mbsync
compatibiliy requires to handle their own database. A backend storing the data
within the Maildir would be great, too (e.g. in a `maildir/mailbox/.state`
path).

## The current architecture

To allow aynchronous I/O, imapfw relies on workers. The engine queries the
drivers.

```

  {worker}                        {worker}                         {worker}
+----------+                    +----------+                     +----------+
|          |      (drives)      |          |      (drives)       |          |
|  driver  |<-------------------|  engine  +-------------------->|  driver  |
|          |                    |          |                     |          |
+----------+                    +----------+                     +----------+

```

Each driver is a "full flavored" driver, with all the chained controllers.
The most important objects passed between the engine and the drivers are the
messages `imapfw/types/message.py`.

## Known pre-requisites for the state backend

* Depends on the combination of both the left and right repositories. Changing
  of repository is not expected because the "previous state" makes only sense
  according to both sides.
* All state backends must share the same internal API.
* Backends are supposedly about the underlying database format (text, sqlite,
  etc).


## The 3-way merge approach

As for offlineimap, it's possible to add a new entry-point to the engine.

```

  {worker}                        {worker}                         {worker}
+----------+                    +----------+                     +----------+
|          |      (drives)      |          |      (drives)       |          |
|  driver  |<-------------------|  engine  +-------------------->|  driver  |
|          |                    |          |                     |          |
+----------+                    +----------+                     +----------+
                                     |
                                     |
  {worker}                           |
+----------+                         |
|          |      (drives)           |
|  state   |<------------------------+
|          |
+----------+

```

#### Pros

* Engine was supposed to be the right place for a 3-way merge algo.

#### Cons

* All the successful writes of the drivers must be forwarded to the state. This
  means engine must be aware of the result of the write operations. Expected
  hard to get it right in fully async environement.



## One side state controller

In this case, the full state backend is run as a controller (so inside a driver
worker).

```

  {worker}                        {worker}                         {worker}
+---------+-------+             +----------+                     +----------+
|         |       |   (drives)  |          |      (drives)       |          |
|  driver | state |<------------|  engine  +-------------------->|  driver  |
|         |       |             |          |                     |          |
+---------+-------+             +----------+                     +----------+

```

#### Cons

* All the successful writes of one side must be forwarded to the other.  This
  means engine must be aware of the result of the write operations for one
  (arbitrary) side, at least.
  * Might be hard to get it right in fully async environement.
  * Is it the expected job for a sync engine?



## worker state and controller

In this case, the state backend is run in a dedicated worker but accessed from a
controller of the drivers worker.

```

      {worker}                    {worker}                            {worker}
+---------+-------+             +----------+                     +-------+----------+
|         |       |   (drives)  |          |      (drives)       |       |          |
|  driver | state |<------------|  engine  +-------------------->| state |  driver  |
|         |       |             |          |                     |       |          |
+---------+-------+             +----------+                     +-------+----------+
              |                                                      |
              |                                                      |
  {worker}    |                                                      |
+----------+  |                                                      |
|          |  |                   (drives)                           |
|  state   +<-+------------------------------------------------------+
|          |
+----------+

```


## Requires further thinking

* Failures on writes for the drivers and the state backend.
* Required internal APIs.
* Events/messages overheads.
* Synchronization locks.
* Simplicity for each component.
* Pro and cons for each approach.

<!--
vim: expandtab ts=2
-->
