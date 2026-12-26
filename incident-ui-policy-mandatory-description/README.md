# Incident UI Policy - Mandatory Description

## Purpose
Make the Description field mandatory when the Incident Priority is P1.

## Business Requirement
The Service Desk Manager wants agents to provide a description for every P1 incident so the incident team has enough details.

## Configuration
- **Table:** Incident
- **Condition:** Priority is 1 - Critical (P1)
- **UI Policy Action:** Description → Mandatory = True
- **On Load:** Enabled
- **Reverse if False:** Enabled
- **Inherit:** As required

## Hands-on
1. Created a UI Policy on the Incident table.
2. Set the condition: Priority is P1.
3. Added a UI Policy Action for Description.
4. Set Mandatory to True.

## Expected Output
When Priority is P1, the Description field becomes mandatory.

For other priorities, the Description field is not mandatory.

**Result:** UI Policy worked successfully.
