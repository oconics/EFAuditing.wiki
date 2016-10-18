# System-wide Auditing Feature​

## Scope of Work

* Capture and log changes made to data across the entire system using an opt-out model​
* Capture Entity, Id, and a summary of changes made and the identity of the user who made them​
* Enable exclusions for designated Entities and/or fields to disable logging

## System Design

* Changes will be stored in a central auditing table named [AuditLog]​
* Entity name and Id of the Entity will be promoted as fields on the auditing table to enable simple querying over the data​
* Summary of changes will be stored using Json formatted data for Updates​
* {field: ‘fieldname’, previousValue: ‘X’, newValue: ‘Y’}​
* For Create actions, previousValue will be null​
* For Delete actions, previousValue will be a snapshot of last state of the entity​
* Each audit row will store the action.  Valid actions are: Create, Update, Delete​
* Note: Soft deletes will get stored as an Update

## Table Schema
The AuditLog table will include the following columns:

* **EventDateTime**	The date and time that the event occurred
* **EventType**	The type of the event - e.g. Create, Update, Delete
* **UserName**	The username of the User who performed the event
* **TableName**	The name of the Entity 
* **EntityId**	The Id of the Entity
* **Differences**	A serialized Json payload of the differences between states

## Exclusions (Opt-Out Model)

* There is a requirement to omit certain entities and fields from Auditing.  This is to ensure that fields such as ETL-* fields and Tables such as the ErrorLog are not subject to auditing.​
* To meet this requirement, an Attribute will be provided which can be applied at either the Entity or at the field level.​