## Summary

The paradigm of storing data in the Opal's database appears to be limited when data are becoming very large (billions of rows, millions of variables) or when data are becoming complex (not a simple 2-dimension dataset, but possibly multiple ones, related to each other as in a domain specific database schema). With such big/complex datasets, it makes no sense to copy them in Opal's space. Only the way to access them (authentication may apply), and eventually the way to retrieve metadata (size, timestamps, description, etc.) should be needed.

When it comes to analyse these large data, most likely in a R/DataSHIELD environment, the same limitations apply because the R server computation capabilities may be limited. Therefore it should be possible to describe computation resources as well.

To address these needs, the concept of a "reference to a resource" is introduced in this specification. A resource can be a dataset (e.g. a file stored in the local file system or in a file store server, a database table, etc.) or a server with some computation capabilities (e.g. execution of the `plink` command through `ssh`, connection to some secure web services, etc.).

There is already a standard for describing the reference to a resource: [Uniform Resource Locator](https://en.wikipedia.org/wiki/URL), URL. This standard is flexible and robust enough (the Web is based on that) to define either a data or service resource location.

This will make Opal more generic, from a data repository to a data hub.

## Rationale

Being able to access big or complex datasets, without facing the limitations due to copying data into Opal and to enforcing a domain specific data model into a 2 dimensional one. The ultimate usage that is envisioned is the DataSHIELD context, where resources must be fully available on the server side (to conduct analytics) without disclosing private information to the client side.

## User Stories

*Describe simply who is doing what and how to obtain the result.*

| #   | Who           | What          | How           | Result        |
| --- | ------------- | ------------- | ------------- | ------------- |
| 1   | data manager  | registers a new resource | by filling a form in a project | resource is referenced |
| 2   | data manager  | applies permissions on a resource | by selecting the resource, subject type and name and level of permission | access to the resource is restricted |
| 3 | datashield user | assigns a resource to a datashield session | by specifying the project's resource unique name | the resource can be used in the R server to perform analysis |
| 4 | developer       | defines a new type of resource, with its form | by developing a resource plugin | new types of resources can be created |

## Scope

Opal internal database, web services and GUI.

## Design and Implementation Plan

*This section should describe a plan of action (the "how") to implement the changes discussed.*

### Domain

### Web Services

### UI Mockups

## Test/Demo Plan

*How can the feature be tested or demonstrated. It is important to describe this in fairly great details so anyone can perform the demo or test.*

## Unresolved Issues

*This should highlight any issues that should be addressed in further specifications, and not problems with the specification itself; since any
specification with problems cannot be approved.*