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

Number of applications

### Output

This rule list the applications having access to monolitic databases.

### Technology

.Net

## Rule 3

### Description

### Rationale

### Scope

### Output

### Technology

## Rule 4

### Description

### Rationale

### Scope

### Output

### Technology






