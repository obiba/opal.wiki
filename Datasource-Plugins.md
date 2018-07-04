> status: in progress

## Summary

The purpose of this specification is to describe the changes to apply to Opal so that it can handle the addition of datasource plugins, i.e. plugins that:

* capture user parameters for building a Magma datasource,
* build a datasource upon opal core request for (meta)data import and export.

## Rational

Have an extendable system that does not require a new release of opal when there is a need for interfacing with a new (meta)data source.

## User Stories

| #  | Who           | What          | How           | Result        |
| -- | ------------- | ------------- | ------------- | ------------- |
| 1  | developer     | implements a new magma datasource | based on datasource SPI |  |
| 2  | administrator | extends opal system import/export capabilities | by installing datasource plugins | user can import/export data in a new format |
| 3  | user          | import/export (meta)data | by selecting a datasource type and providing parameters | (meta)data are imported/exported |

## Scope

opal-spi, opal-core

## Design and Implementation Plan

This feature requires some major architectural changes in Opal:

* definition a magma datasource plugin Service Provider Interface (SPI)
* magma datasources can be discovered at runtime (opal start phase) by inspecting plugins,
* these pluggable datasources specify how to collect datasource parameters (remote server URL, file path, user credentials etc.) with their validation (file extension etc.) and the associated translation,
* the dtos, web services and ui will handle these parameter specification.

### Service Provider Interface

These datasource plugins will not provide a datasource instance: it will provide a datasource factory that will expect optional user parameters and/or plugin static paramaters to make a new magma datasource instance. The plugin will also specify what is the expected usage of the datasources: import, export, meta-data only.

 

### Domain

Currently there are specific DTOs for each type of datasource. Some generic pluggable datasource DTOs will be defined for carrying the datasource parameters form specification (JSON schema-form based, translatable) and the user entries.

### Web Services

### UI Mockups


## Test/Demo Plan

*How can the feature be tested or demonstrated. It is important to describe this in fairly great details so anyone can perform the demo or test.*

## Unresolved Issues

*This should highlight any issues that should be addressed in further specifications, and not problems with the specification itself; since any
specification with problems cannot be approved.*