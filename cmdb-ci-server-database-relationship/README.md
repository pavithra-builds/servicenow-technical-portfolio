# CMDB CI – Server and Database Relationship

## 1. Overview

This hands-on demonstrates creating Configuration Items (CIs) and establishing relationships between a Web Server and a Database Server in ServiceNow CMDB.

## 2. Business Scenario

A Web Server depends on a Database Server to authenticate student login credentials.

If the Database Server goes down, the Web Server cannot authenticate students because the login credentials are stored in the database.

## 3. CI Creation

Created the following Configuration Items:

| CI Type | CI Name |
|---|---|
| Server | PAV_WEBSERVER-PROD |
| Database | PAV_DBSER_PROD |

### CI Tables Used

- `cmdb_ci_server.list` – Created the physical Web Server.
- `cmdb_ci_database.list` – Created the Database Server.

## 4. CI Relationship Configuration

**Relationship Type:** Depends on :: Used by

Configured the relationship between the Web Server and Database Server.

### Parent CI Perspective

- Parent CI: PAV_WEBSERVER-PROD
- Child CI: PAV_DBSER_PROD
- Relationship: Depends on

The Web Server depends on the Database Server for student login authentication.

### Child CI Perspective

From the Database Server perspective:

- Parent CI: PAV_DBSER_PROD
- Related CI: PAV_WEBSERVER-PROD
- Relationship: Used by

The Database Server is used by the Web Server.

## 5. Expected Output

- Both Configuration Items are created successfully.
- The Web Server is connected to the Database Server.
- The relationship is visible from both CI perspectives.
- If the Database Server goes down, the Web Server's student authentication functionality is affected.

## 6. Screenshot

### CI Relationship – Web Server and Database Server

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/b8275d4b-68f5-4943-b9f2-d0ec1c265241" />


## 7. Result

Successfully created Server and Database Configuration Items and established the Depends on :: Used by relationship in ServiceNow CMDB.
