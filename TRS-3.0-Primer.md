TRS 3.0 Primer is an OSLC OP Project Note
_This is a work-in-progress, not yet ready for review._

# 1. Outline

An OSLC Tracked Resource Set (TRS) provides a mechanism for making a set of resources discoverable and for reporting ongoing changes affecting the set. This allows tools to expose a live feed of linked lifecycle data in a way that permits other tools to build, aggregate, and maintain live, searchable information based on that linked data.

TRS Clients can use Tracked Resource Sets to monitor or replicate some of the server’s resources, keeping up to date with changes. A single TRS Client could get information from many different Tracked Resource Sets. For example, a client might get information about requirements from a requirement management TRS, and test cases from a test management TRS, and provide query capabilities to show traceability between requirements and test cases.

This primer serves as a guide to the concepts in the TRS specification, and through the use of simple examples, explains a data provider might expose resources in a TRS and how a TRS client might consume a data provider's TRS. The specification remains the definitive source, and where this primer differs from the specification, the specification should be taken as the authoritative reference.

# 2. Concepts

A _Tracked Resource Set_ (TRS) is a resource that describes the set of _Tracked Resources_ in the TRS. These are defined by a _Base_ set of resources plus _Change Log_ that is a set of ordered TRS _Events_ that apply incrementally relative to the _Base_. The _Base_ represents the set of tracked resources at some specific point in time. The ordering of TRS events after the base is specified by a ``trs:order`` property in each event. Each TRS event has a type which is one of the following:
1. ``trs:Creation`` signifies that a tracked resource is created.
2. ``trs:Modification`` signifies that a tracked resource is modified.
3. ``trs:Deletion`` signifies a tracked resource is deleted.

Example:

```
Base:
    uri1
    uri2

Change Log Events:
    trs:order=1, trs:Creation uri3
    trs:order=2, trs:Modification uri2
    trs:order=3, trs:Creation uri4
    trs:order=4, trs:Deletion uri1
    trs:order=5, trs:Deletion uri4
```

The base contains tracked resources ``uri1`` and ``uri2``. After the point in time represented by the base, the change log describes the following _ordered_ sequence of changes:
1. A new tracked resource ``uri3`` was created.
2. Tracked resource ``uri2`` was modified.
3. A new tracked resource ``uri4`` was created.
4. Tracked resource ``uri1`` was deleted.
5. Tracked resource ``uri4`` was deleted. 

This represents a TRS that currently contains ``uri2`` and ``uri3``. The ordering of events is critical. For example, if the event for the creation of ``uri4`` had an order of 6, then the final result is that the TRS contains ``uri4``, and this is different from the intended result.

Over time, the change log will continue to accumulate TRS events and without some means to limit its size, would become unmanageable and burdensome for servers to persist, and for clients to consume. The TRS specification addresses this through truncating change logs and rebasing. After a change log truncation and rebase, the earlier example might become:

```
Base:
    uri2
    uri3
    uri4

Change Log Events:
    trs:order=5, trs:Deletion uri4
```

# 3. Starting with an empty TRS

A GET of the TRS URI might return:
```
:trs
    a trs:TrackedResourceSet ;
    trs:base :trsBase ;
    trs:changeLog [
        a trs:ChangeLog ;
    ] .
```

This references a TRS base at ``:trsBase`` and a in-line change log that has no events.
A GET of the TRS base must return a _redirect_ to the first page of the TRS base. A TRS base is a _paged linked data platform container_
and the redirect is part of the specification of such containers. The response to the automatic GET of the redirected URI might be:
```
:trsBase
    a    ldp:#DirectContainer ;
    trs:cutoffEvent () ;
    ldp:hasMemberRelation ldp:member ;
    ldp:membershipResource :trsBase .
```

That base resource is a _Linked Data Platform Container_ with no members (there are no tracked resources in the base), and with no _cutoff event_. The _cutoff event_ comes only becomes relevant once a _change log_ is truncated.

A client reading the TRS for the first time would:
1. GET the TRS and determine the URI of the TRS base.
2. GET the TRS base and record the tracked resources in the TRS base. In this case, this is an empty set.
3. Look at the change log in the TRS from step 1 and process the events there, starting with the highest ``trs:order``. Since there are
no events in the change log, there are no tracked resources in the change log.

The result is the client sees a TRS with no member tracked resources.


# 4. Adding TRS events

Consider that our example data provider adds a tracked resource ``:tracked1``.
The change log should contain a ``trs:Creation`` event (or a ``trs:Modification`` event) for ``:tracked1``.
While a ``trs:Creation`` event more accurately describes the creation of a tracked resource, clients should treat an
initial ``trs:Modification`` event equivalently to a creation event.

A GET on ``:trs`` might return:
```
:trs
    a trs:TrackedResourceSet ;
    trs:base :trsBase ;
    trs:changeLog [
        a trs:ChangeLog ;
        trs:change <urn:example:example.com:2021-02-05T17:39:33.000Z:1> .
    ] .

<urn:example:example.com:2021-02-05T17:39:33.000Z:1>
    a trs:Creation ;
    trs:changed :tracked1 ;
    trs:order "1"^^xsd:integer .
```

There are several things worthy of note:

1. The ordering of the events referenced in the change log is determined by the ``trs:order`` property of each of the referenced events. It's required that events describing later changes must have unique and higher order values than earlier events.
2. The RDF data type for ``trs:order`` should be ``xsd:integer`` (and not ``xsd:int``) because, over time, new order values could become
arbitrarily large and beyond the range of, for example, a 32-bit integer.
2. The URI of an event in the change log should be stable over time. For example, if a TRS gets truncated and/or rebased, existing
events in the change log should retain the same URI, and it should never be the case that a new event reuses a URI that was used
for some earlier (and now possibly truncated) event.

The TRS base was not changed by this operation. 

A client that had earlier read the empty TRS would now:
1. GET the TRS.
2. Look at the change log process the events there, starting with the highest ``trs:order`` continuing until the last processed event (in this case none) was encountered. It records the creation of ``:tracked1``.
3. Record the ``trs:order`` of the most recently processed event. In this example, that is ``1``.

The client should therefore see the TRS as having members ``:tracked1``.

Now consider that our example data provider adds a tracked resource ``:tracked2``.

A GET on ``:trs`` might return:
```
:trs
    a trs:TrackedResourceSet ;
    trs:base :trsBase ;
    trs:changeLog [
        a trs:ChangeLog ;
        trs:change <urn:example:example.com:2021-02-05T17:39:33.000Z:1> ;
        trs:change <urn:example:example.com:2021-02-05T17:40:12.000Z:2> .
    ] .

<urn:example:example.com:2021-02-05T17:39:33.000Z:1>
    a trs:Creation ;
    trs:changed :tracked1 ;
    trs:order "1"^^xsd:integer .

<urn:example:example.com:2021-02-05T17:40:12.000Z:2>
    a trs:Creation ;
    trs:changed :tracked2 ;
    trs:order "2"^^xsd:integer .
```

The client that previously read the TRS would:
1. GET the TRS.
2. Look at the change log process the events there, starting with the highest ``trs:order`` continuing until the last processed event (in this case with ``trs:order`` ``1``) was encountered. It records the creation of ``:tracked2``.
3. Record the ``trs:order`` of the most recently processed event. In this example, that is ``2``.

The client should therefore see the TRS as having members ``:tracked1`` and ``:tracked2``.