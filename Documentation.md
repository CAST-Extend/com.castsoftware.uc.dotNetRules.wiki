# Description
The extension contains quality rules that detects defects related to the architecture of the .Net applications.
The list of the rules is defined below.
 
# Versions
1.0.0 - alpha1
# CAST AIP compatibility

The rules are complaint with the folowing  CAST AIP versions:

* CAIP 8.3.0

# List of rule

## Avoid busy databases



### Description
This rule check all the applications that use databases directly, without the use of any framework.

### Rationale
Many database systems can run code. Examples include stored procedures and triggers. Often, it's more efficient to perform this processing close to the data, rather than transmitting the data to a client application for processing. However, overusing these features can hurt performance, for several reasons:

•  The database server may spend too much time processing, rather than accepting new client requests and fetching data. 
•  A database is usually a shared resource, so it can become a bottleneck during periods of high use. 
So in order to solve the issue it is recommended move processing from the database server into other application tiers. Ideally, you should limit the database to performing data access operations, using only the capabilities that the database is optimized for, such as aggregation in an RDBMS.

### Scope


### Output

List of applications using the database directly, without the use of any framework.

### Technology

.Net


## Avoid Monolithic databases

### Description

This rule detect all the applications having monolitic databases

### Rationale

Modern systems often have additional functional and nonfunctional requirements, and need to store many heterogenous types of data, such as documents, images, cached data, queued messages, application logs, and telemetry.
 
Following the traditional approach and putting all of this information into the same data store can hurt performance, for two main reasons:
•	Storing and retrieving large amounts of unrelated data in the same data store can cause contention, which in turn leads to slow response times and connection failures.
•	Whichever data store is chosen, it might not be the best fit for all of the different types of data, or it might not be optimized for the operations that the application performs. 
In order to fix the issue, it is recommended to separate data according to its use. For each data set, select a data store that best matches how that data set will be used.


### Scope

Number of applications.

### Output

This rule list the applications having access to monolitic databases.

### Technology

.Net

## Avoid having Extraneous Fetching

### Description

This rule list all the application that have a Extraneous Fetching

### Rationale

For an application, retrieving more data than needed for a business operation can result in unnecessary I/O overhead and reduce responsiveness. This occur if the application tries to minimize I/O requests by retrieving all of the data that it might need. For example, an application might fetch the details for every product in a database. But the user may need just a subset of the details (some may not be relevant to customers), and probably doesn't need to see all of the products at once. Even if the user is browsing the entire catalog, it would make sense to paginate the results — showing 20 at a time, for example.

### Scope

Number of applications.

### Output

This rule list the applications having extraneus fetching.

### Technology

.Net

## Avoid having style values in the control markup, and instead set formatting values in CSS stylesheets



### Description
the rule list all the applications having values in control markups and instead formating values in CSS stylesheets.

### Rationale

Using CSS stylesheets increase the productivity as each control contains a lot of properties, that need to be updated all the time. 

### Scope

the rule concerns entire application.

### Output

the rule list the applications having style values in the control markup, and instead set formatting values in CSS stylesheets

### Technology

.Net


# How to install the rules

## Check the rules in Architecture Checker

## Add the rules to your application







