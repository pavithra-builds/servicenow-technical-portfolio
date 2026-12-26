# Incident Assignment Automation

## 1. Overview

This hands-on demonstrates automatic assignment of incidents using Assignment Rules and Assignment Data Lookup Rules in ServiceNow.

The objective is to reduce manual assignment and automatically route records to the appropriate assignment groups based on predefined conditions.

## 2. Hands-on 1: Assignment Rule

### Business Requirement

Automatically assign incidents to the appropriate assignment group based on the selected Category.

### Configuration Details

- **Table:** Incident `[incident]`
- **Rule Type:** Assignment Rule
- **Condition:** Category is Network
- **Assignment Group:** Network Infra

### Implementation

1. Created an Assignment Rule for the Incident table.
2. Configured the condition as Category = Network.
3. Selected the existing Network Infra assignment group.
4. Saved and activated the rule.
5. Created a new incident with the Category set to Network.

### Expected Output

When an incident is created with the Category set to Network, the Assignment Rule automatically assigns the incident to the Network Infra group when the rule conditions are met.

### Result

Successfully implemented automatic incident assignment based on the selected category.

## 3. Hands-on 2: Assignment Data Lookup Rule (ADL)

### Business Requirement

Automatically populate assignment-related fields based on predefined lookup conditions.

### Implementation

1. Created an Assignment Data Lookup Rule.
2. Configured the required matching conditions.
3. Defined the corresponding assignment field values.
4. Tested the rule by creating or updating a matching record.

### Expected Output

When the configured conditions are satisfied, ServiceNow automatically populates the applicable assignment fields based on the lookup configuration.

### Supported Tables

Assignment Data Lookup Rules support specific task tables, including:

- Incident
- Problem
- Change Request

They are not a universal replacement for Assignment Rules and should not be assumed to work on every table.

## 4. Assignment Rule vs Assignment Data Lookup Rule

| Feature | Assignment Rule | Assignment Data Lookup |
|---|---|---|
| Purpose | Assign records based on conditions | Populate fields using lookup conditions |
| Assignment Group | Yes | Yes, when configured |
| Matching Conditions | Yes | Yes |
| Table Support | Supported tables | Specific supported task tables |
| Automation | Automatic assignment | Automatic field population |

**Note:** Table availability and execution behavior depend on the ServiceNow configuration and supported table extensions.

## 5. Screenshots

### Assignment Rule Configuration and Expected Output

<img width="443" height="117" alt="image" src="https://github.com/user-attachments/assets/5b9a11ea-7e06-437c-ae2b-878ab331fd3f" />

### Assignment Data Lookup Configuration and Expected Output
<img width="446" height="121" alt="image" src="https://github.com/user-attachments/assets/6311665c-d9b5-4fec-8b19-c511789f20c2" />


## 6. Conclusion

Successfully practiced Assignment Rules and Assignment Data Lookup Rules in ServiceNow.

These hands-on exercises demonstrate how assignment automation reduces manual work and improves incident routing.
