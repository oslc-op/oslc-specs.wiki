Configuration Management 3.0 Primer is an OSLC OP Project Note

# 1. Outline

The OSLC Configuration Management specification is a reference for servers that want to expose configuration management to OSLC clients.
However, the specification is not organized as a tutorial or introduction about how to implement an OSLC configuration management
compliant server or adapter.

This primer serves as a guide to the concepts in the specification, and through the use of simple examples, explains how
versioning and configurations are represented, how and when local configurations and global configurations are used, and
lists the elements that an implementation should consider. The specification remains the definitive source, and where this primer
differs from the specification, the specification should be taken as the authoritative reference.

# 2. Concepts

[Configuration Management on Wikipedia](https://en.wikipedia.org/wiki/Configuration_management) defines Configuration Management as follows:
> Configuration management (CM) is a systems engineering process for establishing and maintaining consistency of a product's performance, functional, and physical attributes with its requirements, design, and operational information throughout its life.

In Configuration Management, artifacts are versioned. For example, a new requirement R1 might be defined and created. Once the content of that requirement is checked in or committed, version 1 of that requirement R1 exists. At that point, the contents of version 1 cannot be changed. If changes are required, the content is changed, and when checked in or delivered, results in version 2 of requirement R1. Version 2 of R1 was created from, or derived from, version 1 of R1. The sequence of versions of that requirement comprise its _version history_. In OSLC Configuration Management, the term _concept resource_ is used to mean all the versions of some artifact. In our example, requirement R1 is a concept resource (no version is specified), and requirement R1 version 1 is a specific version of that concept resource. Many versioning systems exist, and there are a number of different approaches as to how artifacts are versioned, when those versions are created, and when a version becomes non-modifiable. However, all versioning systems support some notion of when a change is committed, the version that records that change becomes non-modifiable.
The OSLC Configuration Management specification does not define how versioning should be implemented. For example, some versioning systems
assign _version identifiers_ separately for each versioned resource, while other versioning system version an entire repository so that a
version identifier is "global" across all versioned resources. Servers are free to choose existing versioning systems, or implement a 
versioning system of their own design. 

An important element of Configuration Management is a _configuration_. A configuration defines what set of version artifacts are used in that configuration. For example, configuration C1 might use version 1 of requirement R1, and configuration C2 might use version 2 of requirement R1. New artifacts might be added to or obsolete artifacts removed from a configuration. The configuration therefore provides a view of the appropriate artifacts and versions of those artifacts that apply in that configuration. The OSLC Configuration Management specification defines this in terms of _selections_. A configuration might reference a _selection_ that in turn references the specific version artifacts that belong in that configuration.

In OSLC Configuration Management, a _stream_ is a modifiable configuration in which artifacts may be added or removed, or a different version of an artifact may be selected by a user to replace some other version of that artifact. Streams are the configurations in which ongoing work is performed. An essential element of Configuration Management is the ability to create a non-modifiable record of the set of version artifacts at specific milestones or points in time in order to provide traceability and auditing. In OSLC Configuration Management, a _baseline_ is a non-modifiable configuration whose set of version artifacts are also non-modifiable. Usually a baseline is created from a stream, recording the state of that stream. The stream continues to be modifiable, but the baseline is now a non-modifiable record of the state of the stream at the time the baseline was created. Every configuration is associated with a _component_. A _component_ is a unit of organization consisting of a set of version resources. When a _baseline_ is created from a _stream_, both the baseline and the stream are for the same _component_. The granularity of a component is up to an application designer.

OSLC Configuration Management supports the idea that a configuration may be a container of other configurations. The term _contribution_ describes a resource that has both a _contribution order_ property and a reference to a configuration that is used by a parent configuration. Strictly speaking, the term _contribution_ means a contribution resource, but is sometimes used informally as a shorthand for child configuration which is a _contributed configuration_. Configurations may thus form a _hierarchy_ of configurations. The term _global configuration_ is used to describe a configuration that aggregates configurations, especially those from other configuration management servers. For example, a global configuration might have contributions from a requirements management server, a quality management server, and a source code control server. The global configuration thus represents the state of version artifacts across those application servers.

# 3. Representation of version artifacts

We will use an example of two requirements, A and B, in order to explain some of the concepts and representations.
From a concept resource point of view, one might think of the requirements as having some basic properties as shown below.
Requirement B *refines* requirement A.

```
Requirement_a
id: a
name: "Requirement A"
description: "A description of requirement A"


Requirement_b
id: b
name: "Requirement B"
description: "A description of requirement B"
refines: Requirement_a
```
Let's look at a possible RDF representation of requirement A version 1 (`requirementA-v1`). 
The RDF graph of `requirementA-v1` might look something like:
```
:requirementA-v1
    a oslc_config:VersionResource ;
    dcterms:isVersionOf :requirementA .
:requirementA
    a oslc_rm:Requirement ;
    oslc_config:versionId "v1" ;
    dcterms:identifier "A" ;
    dcterms:title "Requirement A"^^rdf:XMLLiteral ;
    dcterms:description "A description of requirement A version 1"^^rdf:XMLLiteral .
```
There are two important things to note:
1. The main properties of the requirement are made using a subject URI of the _concept resource_ `:requirementA` and **not**
the URI of the specific version `:requirementA-v1`. This is done so that the same subject is used for properties of all the
versions of that concept resource. A query against the concept URI `:requirementA` and `dcterms:description` would give the descriptions of requirement A across all versions.
2. There are a few statements made using the subject URI of the version resource `:requirementA-v1` that specify the
artifact is a version resource and its concept resource.

Now consider that requirement A has been updated with a new description, resulting in version 2 (`requirementA-v2`):
```
:requirementA-v2
    a oslc_config:VersionResource ;
    dcterms:isVersionOf :requirementA ;
    prov:wasRevisionOf :requirementA-v1 .
:requirementA
    a oslc_rm:Requirement ;
    oslc_config:versionId "v2" ;
    dcterms:identifier "A" ;
    dcterms:title "Requirement A"^^rdf:XMLLiteral ;
    dcterms:description "A description of requirement A version 2 (changed description)"^^rdf:XMLLiteral .
```

The statements using subject URI `:conceptResourceA-v2` include `prov:wasRevisionOf :requirement-v1`, indicating
that version 2 was derived from or created from version 1 of requirement A. The `dcterms:description` of the
concept resource specifies the changed description for version 2. 

Similarly, one might have requirement B version 1 (`requirementB-v1`):
```
:requirementB-v1
    a oslc_config:VersionResource .
    dcterms:isVersionOf :requirementB .
:requirementB
    a oslc_rm:Requirement ;
    oslc_config:versionId "v1" ;
    dcterms:identifier "B" ;
    dcterms:title "Requirement B"^^rdf:XMLLiteral ;
    dcterms:description "A description of requirement B version 1"^^rdf:XMLLiteral ;
    oslc_rm:refines :conceptResourceA .
```

Note that the `oslc_rm:refines` link is to the _concept resource_ of requirement A `:requirementA` and **not** to a version 
of that requirement. While an implementation _could_ link to a specific version artifact, that's usually undesirable.
Consider what would happen if `requirementB-v1` referenced `requirementA-v1`. When version 2 of requirement A
is created, one might want requirement B to reference it. This would require that a new version 2 of requirement B be created
in order to update that link. This results in a lot of new versions because the links themselves are referencing specific versions.
If the link references the concept resource, the _resolution_ of which version of requirement A is referenced, is
decoupled and deferred. A user that views requirements A and B in a particular _configuration context_ will see the
versions of both requirements _resolved_ in that configuration context. If requirement A was updated to version 2 in 
that context, then `requirementB-v1` will have a _refines_ link that now _resolves_ to `requirementA-v2`.
This avoids the need to update requirement B to reference that new version of requirement A. 

Typically applications provide some means for a user to select their _configuration context_ in their user interface. 
For work in progress, this is usually a stream. If the user wants to see the versions of artifacts that were used at an important
milestone, they would typically select the baseline that was created for that milestone. From a REST API standpoint, a configuration
context can be specified using either a `Configuration-Context` header or a `oslc_config.context` parameter in the request.

# 4. Local configurations

A configuration created in and used by an application to manage the selected versions in that configuration is called a _local configuration_.
Using the previous example based on requirements, let's imagine we have a stream in a requirements management application
that selects requirements `requirementA-v1` and `requirementB-v1`.
The RDF representation of that stream might be as follows:
```
:rmStream1
    a oslc_config:Stream ;
    dcterms:title "First requirements management stream"^^rdf:XMLLiteral ;
    oslc_config:component :rmComponent1 ;
    oslc_config:selections :rmStream1Selections ;
    oslc_config:acceptedBy oslc_config:Configuration .
```

A configuration always has a component. The stream references one or more _selections_ resource(s) that specify what version artifacts are
selected by the stream. In our example, the selections resource might be as follows:
````
:rmStream1Selections
    oslc_config:selects :requirementA-v1, :requirementB-v1 .
````

A user might want to capture the state of that stream by creating a _baseline_. The RDF representation of such a baseline
might be as follows:
```
:rmBaseline1
    a oslc_config:Baseline;
    dcterms:title "First requirements management stream (first baseline)"^^rdf:XMLLiteral ;
    oslc_config:component :rmComponent1 ;
    oslc_config:selections :rmBaseline1Selections ;
    oslc_config:baselineOfStream :rmStream1 ;
    oslc_config:acceptedBy oslc_config:Configuration .
```
The `oslc_config:baselineOfStream` property specifies the stream that the baseline was created from.
The selections resource referenced by that baseline might be as follows:
````
:rmBaseline1Selections
    oslc_config:selects :requirementA-v1, :requirementB-v1 .
````

Creating that baseline from the stream results in that stream's representation including an [updated]
`oslc_config:latestBaseline` property:
```
:rmStream1
    a oslc_config:Stream ;
    dcterms:title "First requirements management stream"^^rdf:XMLLiteral ;
    oslc_config:component :rmComponent1 ;
    oslc_config:selections :rmStream1Selections ;
    oslc_config:acceptedBy oslc_config:Configuration ;
    oslc_config:latestBaseline :rmBaseline1 .
```

When requirement A was changed to create version 2, the stream `rmStream1` would be updated to select that version:
````
:rmStream1Selections
    oslc_config:selects :requirementA-v2, :requirementB-v1 .
````

The baseline `rmBaseline1` continues to select `:requirementA-v1` and `:requirementB-v1`. The selections of
a baseline cannot be modified. The baseline therefore serves as a non-modifiable record of the state of the
stream from which it was created at a specific point in time.


# 5. Global configurations

A _global configuration_ is a configuration used to assemble other configurations into a hierarchy. To understand the usage,
let's consider that we have a quality management application that has a test case testCaseA that validates requirementA.
Version 1 of that test case might have an RDF representation as follows:
```
:testCaseA-v1
    a oslc_config:VersionResource ;
    dcterms:isVersionOf :testCaseA ;
:testCaseA
    a oslc_qm:TestCase ;
    dcterms:title "Test case validating requirement A"^^rdf:XMLLiteral ;
    dcterms:description "Details of how the test case validates requirement A"^^rdf:XMLLiteral ;
    oslc_qm:validatesRequirement :requirementA .
```

In this example, the quality management application has its own local stream that selects `testcaseA-v1`:
```
:qmStream1
    a oslc_config:Stream ;
    dcterms:title "First quality management stream"^^rdf:XMLLiteral ;
    oslc_config:component :qmComponent1 ;
    oslc_config:selections :qmStream1Selections ;
    oslc_config:acceptedBy oslc_config:Configuration .
```
with its referenced selections resource:
````
:qmStream1Selections
    oslc_config:selects :testCaseA-v1 .
````

A user looking at test cases in the context of configuration `qmStream1` would see `testCaseA-v1`. That test case has
a _validates requirement_ link to requirement A. However, in that configuration context, it is not possible to
_resolve_ the link to a version of the requirement concept resource because that is managed by the requirement management
application and not the quality management application.

This is where a _global configuration_ is useful. As an example, say we have a global stream that has
_contributions_ from `rmStream1` and `qmStream1`. Its RDF representation might be as follows:
```
:globalStream1
    a oslc_config:Stream ;
    dcterms:title "First global stream"^^rdf:XMLLiteral ;
    oslc_config:accepts oslc_config:Configuration ;
    oslc_config:acceptedBy oslc_config:Configuration ;
    oslc_config:contribution :contribution1, :contribution2 .
:contribution1:
    oslc_config:configuration :rmStream1 ;
    oslc_config:contributionOrder "1" .
:contribution2:
    oslc_config:configuration :qmStream1 ;
    oslc_config:contributionOrder "2" .
```

A user is working in the configuration context `globalStream1`. In the requirements management application, when the user
looks at the requirements for component `rmComponent1`, they see `requirementA-v2` and `requirementB-v1`. The requirements
management application resolves the component `rmComponent1` in the context of global configuration `globalStream1`.
The global configuration has only one contribution associated with `rmComponent1` and that's for the local configuration
`rmStream1`. That local configuration selects `requirementA-v2` and `requirementB-v1`. Similarly, in the
quality management application, when the user looks at the test cases for component `qmComponent1`, they see
`testCaseA-v1`.

For that test case, the quality management user sees the _validates requirement_ link to `requirementA-v2`. The quality management
application only knows the link is to the test case concept resource `requirementA` and cannot resolve which version of that
requirement is referenced. This is because the requirements management application that owns that requirement manages
the configurations that select it. So how does the quality management application resolve the link to the requirement to a specific
version? 

When referencing that requirement, it uses a `oslc_config.context` query parameter or a `Configuration-Context` header
with a value that is the URI of the configuration context. For example `":requirementA?oslc_config.context=':globalStream1'"`. 
The parameter value is shown here without URL encoding for clarity. In practice, parameter values should be URL encoded.
When the requirements management application gets a request to fetch that requirement, it resolves the concept resource URI
in the specified configuration context. In this example, it knows that the requirement concept resource `requirementA` is owned
by component `rmComponent1`, and resolves that component in the global configuration context `globalStream1` to the 
local configuration `rmStream1`, and then resolves the requirement concept resource `requirementA` to `:requirementA-v2`.

How does an application resolve a component in a global configuration context to a local configuration?

This is implementation dependent. Each time such resolution is required, an application _could_ fetch the global configuration, 
determine its contributions, and then fetch each of those recursively to construct a _contribution tree_ of nodes, each node 
being associated with a configuration URI and a component URI. The application can then traverse that tree in the correct 
order defined by the OSLC Configuration Management specification to determine the first local configuration for a specified 
component of interest. However, in practice, constructing a contribution tree by fetching data
each time a component needs to be resolved to a local configuration does not scale well or provide the performance required
for frequent resolution. Implementations commonly use some form of caching of that
data and use an implementation dependent way of maintaining that cached data.

Global configurations therefore fulfill two important functions:
* They allow a configuration context to be used across applications that allow an application to resolve their concept
resources to the right versions.
* They allow links between concept resources in _different_ applications to be viewed and navigated to the right versions of
those artifacts in that configuration context.

# 6. Component skew and contribution order

Consider a global stream `globalStream2` that has contributions from `rmStream1`, `rmBaseline1`, and `qmStream1`
in that order. `rmStream1` and `rmBaseline1` are for the same _component_. Where a configuration hierarchy has contributions
from two _different_ configurations of the same component, this is called _component skew_.

When resolving the concept `requirementA` in the context of `globalStream2`, should this resolve to 
`requirementA-v2` selected by `rmStream1` or `requirementA-v1` selected by `rmBaseline1`? 
The component skew is resolved by ordering of the contributions.
The `oslc_config:contributionOrder` property of contributions defines the ordering of the contributions.
Since `rmStream1` is ordered before `rmBaseline1`, that stream is chosen, and the `requirementA` resolves to
`requirementA-v2`.

# 7. Branching
The OSLC Configuration Management specification does not define whether a versioning system should support
branching and/or parallel versions, and if so how these are managed. Some versioning systems support
branches as first-class objects, and there are actions to create branches. Some versioning system
handling branching by copying data into different paths in the repository, referencing the shared
artifacts. Other versioning systems regard branching as simply parallel versions,
perhaps for different variants or purposes. Because of these different approaches, branching is
not covered by the specification so that it remains implementable across a wider range of systems.

From an OSLC standpoint, clients create new versions of concept
resources specifying the version from which the new version will be derived. For example, `requirementA-v2`
might be created from `requirementA-v1`. If a client then requests a new version be created from `requirementA-v1`
an implementation that supports branching might create `requirementA-v2.1` as a parallel version to `requirementA-v2`.
An implementation that only supports linear versioning might fail the request. 



# 8. Implementation elements

## 8.1 Introduction
When adding support for OSLC Configuration Management to an application, or writing an adapter to provide
such support to an existing application, there are a number of elements to the implementation.
To gain the full power of configuration management, an implementation should support both version artifacts and configurations.
An implementation need not follow the ordering of the following sections. However, the ordering reflects some of the dependencies
that an implementation is likely to face. For example, versioned artifacts belong to a component, so support
for components might be better implemented before versioned artifacts. Within each section, a minimal set of elements
is described, followed by optional elements. An implementation might want to tackle the minimal elements first, then
revisit each of the sections and consider tackling some or all of the optional elements.

Some applications support a notion of a _project_ or _project area_ that serve as a container of resources and for
managing access to those resource in that container. While this notion is not part of any OSLC specification, it is mentioned here
because it may affect the implementation. Applications that support this or similar containers, might want to
declare a separate `oslc:ServiceProvider` for each such container. For example, this is a common convention for
IBM Jazz applications. 

## 8.2 Local components

### 8.2.1 Minimal elements
At a minimum, an implementation should provide REST support for:
* `GET` of a component URI. The RDF of a component should include a `oslc_config:configurations` statement to a _Linked Data Platform Container_ (LDPC). The response should include an `Etag` header whose value represents the state of the component.
* `PUT` of a component. The implementation should require the use of an 'If-match' header whose value matches the current Etag.
* `GET` of a component's configurations LDPC, returning a container that references all the configurations of that container.

While it is valid to create a component that initially does not have any configurations, it is good practice when 
creating a component to do either of:
* Create an empty initial baseline, then create an empty default stream from that baseline.
* Create an empty default stream.


### 8.2.2 Optional elements
* Support resource shapes for components. Each component should include in its RDF representation an `oslc:instanceShape` 
property that references a resource shape for that component. 
* Support an OSLC selection dialog of components. This should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog`.
* Support for an `oslc:CreationFactory` for components. This should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog`. The creation factory should reference a resource shape for components.
* Support `POST` on a component's configurations LDPC as a means of creating a new stream for that component.
* Support OSLC query on components. An `oslc:QueryCapability` should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog`. The query capability should reference a resource shape for the query container, and that
resource shape should reference a value shape for the components that might be returned in that container.

## 8.3 Local configurations

### 8.3.1 Minimal elements
At a minimum, an implementation should provide REST support for:
* `GET` on a local configuration URI. The RDF representation should include a `oslc_config:selections` statement to a selections resource. The
response should include an `Etag` header whose value represents the state of that stream.
* `PUT` of a local configuration. The implementation should require the use of an 'If-match' header whose value matches the current Etag.
* `GET` on a selections resource. The RDF representation should include a `oslc_config:select` statement to each version
resource URI selected by that configuration.

### 8.3.2 Optional elements
* Support resource shapes for local configurations. Each configuration should include in its RDF representation an `oslc:instanceShape` 
property that references a resource shape for that configuration. 
* Support `oslc_config:streams` property in the RDF of a local baseline, and support a `GET` on that LDPC. 
Optionally support `POST` on that LDPC as a means of creating a stream from the local baseline.
* Support `oslc_config:baselines` property in the RDF of a local stream, and support a `GET` on that LDPC. 
Optionally support `POST` on that LDPC as a means of creating a baseline from the local stream.
* Support an OSLC selection dialog of configurations. This should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog` and its referenced `oslc:serviceProvider` members.
* Support for an `oslc:CreationFactory` for configurations. This should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog` and its referenced `oslc:serviceProvider` members. The creation factory should reference a resource shape for configurations.
* Support OSLC query on configurations. An `oslc:QueryCapability` should be declared in an `oslc:Service` that is discoverable from a
`oslc:ServiceProviderCatalog` and its referenced `oslc:serviceProvider` members. The query capability should reference a resource shape
for the query container, and that resource shape should reference a value shape for the configurations that might be returned 
in that container.
* Support `DELETE` of a local configuration.


# 8.4 Concept resources and version resources

## 8.4.1 Minimal elements
At a minimum, an implementation should provide REST support for:
* `GET` on a version resource URI. The RDF representation of the version resource should:
   * Include statements against the version URI declaring it of type `oslc_config:versionResource`, and `dcterms:isVersionOf` referencing
     the concept resource URI.
   * Include statements about the properties of the resource using the concept resource URI as the subject.
* `GET` on a concept resource with a local configuration context specified by a `oslc_config.context` query parameter or header. This
  should resolve the concept resource to the version resource and return the RDF of that version resource. This requires that the
  application be able to determine the component to which a specified concept resource belongs.

## 8.4.2 Optional elements
* Support `GET` on a concept resource with a global configuration context specified by a `oslc_config.context` query parameter or header. This
  should resolve the concept resource in the context of that global configuration to the version resource and return the RDF of that 
  version resource. This is required if the application is to be used with global configurations. The only mechanism for resolving a local
  component to a local configuration in a global configuration context covered by the specification is for an application to `GET` the
  global configuration to discover its contributions, and then repeat this recursively on the contributions to discover the contribution
  hierarchy. Doing this each time resolution is required is likely to be expensive. Implementations should consider whether some form
  of local caching of contribution trees is required to meet performance goals of the application.
* Support `GET` on a concept resource without a configuration context specified by a `oslc_config.context` query parameter or header. The
  application should determine a _default configuration_, and then use that as the configuration to resolve the concept resource.
  should resolve the concept resource in the context of that global configuration to the version resource and return the RDF of that 
  version resource. This is required if the application is to be used with global configurations.
* Support `POST` to a component with a `oslc_config.context` query parameter or header to create a new concept resource.
* Support `DELETE` of a version resource with a `oslc_config.context` query parameter or header to delete the current mutable version
  resource from a specified stream.
* Support an `oslc:CreationFactory` that can create new concept resources and their initial version in the context of a configuration.

# References
[https://oslc-op.github.io/oslc-specs/specs/config/oslc-config-mgt.html](https://oslc-op.github.io/oslc-specs/specs/config/oslc-config-mgt.html)