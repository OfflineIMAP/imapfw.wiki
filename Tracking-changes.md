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
* With a correct state backend we should be able to avoid unnecessary remote
  requests.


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

## local state on each driver

In this setting, we attach an independent local state on every driver via a controller. The local state, remembers "last known state for the data on that driver", and is not linked in any way to the other end of the sync.

```

      {worker}                    {worker}                            {worker}
+---------+-------+             +----------+                     +-------+----------+
|         |       |   (drives)  |          |      (drives)       |       |          |
|  driver | state |<------------|  engine  +-------------------->| state |  driver  |
|         |       |             |          |                     |       |          |
+---------+-------+             +----------+                     +-------+----------+

```

#### merge engine - variant 1

The state-controller has an API that returns a list of changes since last known state. For example: `add new message with uid xxx`, or `add read flag to message with uid xxx`. 

The merge engine will collect the changes one end and execute them on the other. It needs to be aware of conflicting actions, and somehow resolve them, either automatically (one end has priority), failing, or requesting user action.

When the engine is satisfied that a uid is in sync, it should notify both ends to update their cached state. The cached state should not be updated by the controller on reads, probably could be updated on writes.

This would play nice with features like offlineimap's `maxage`. On the other hand, both replicas may drift away from each other. So maybe we need to list all the messages on both ends and make sure that the data coincides after a sync.


#### merge engine - variant 2

We do a usual 3-way merge, with a first step that compares the last known states on both ends. If they differ we fail and ask the user to take action. If they coincide, we can do a usual 3-way merge as in offlineimap.

Last known states may diverge in case of failure, or interruption. So it is something we should not regard as rare. Maybe this variant is not an option then...


#### Pros
* The state is local to a driver, so no need to propagate successful writes from one driver to the other. It probably makes it more robust in case of failure.

* The merge engine seems amenable to a reasonably async implementation. It can start working while the "change messages" keep comming. It requires some degree of synchronization between both ends. One possibility: the messages should come in uid order, so that the merge engine can be sure that a change is free of conflict, when both ends are passed beyond that uid.


#### Cons
* The engine will be more complex, or at least different to the offlineimap approach.

* There may be irreconciliable states in which the last known state on both ends do not match, and no reasonable action is available. Those will be rare, but need to be dealt with.


## Requires further thinking

* Failures on writes for the drivers and the state backend.
* Required internal APIs.
* Events/messages overheads.
* Synchronization locks.
* Simplicity for each component.
* Pro and cons for each approach.
* Do we use uids? what about imap to imap syncs? what about non-imap drivers?

<!--
vim: expandtab ts=2
-->
