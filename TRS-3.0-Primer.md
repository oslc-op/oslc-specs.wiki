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

# 4. Adding TRS events





