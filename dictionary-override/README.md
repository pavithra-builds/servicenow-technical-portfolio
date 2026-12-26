# Dictionary Override – ServiceNow

**Business Requirement:**

The manager wants the Description field to be mandatory on every Change Request because CAB meetings require detailed information.

The Incident and Problem tables should not be affected.

## 2. Hands-on Steps

1. Open the **Dictionary Entry** of the Task table.
2. Open the **Description** field.
3. Navigate to **Dictionary Overrides**.
4. Click **New**.
5. Select the **Change Request [change_request]** table.
6. Enable **Override Mandatory**.
7. Set **Mandatory** to True.
8. Click **Submit**.

## 3. Expected Output

- **Change Request:** Description field becomes mandatory.
- **Incident:** No changes. Behaves as before.
- **Problem:** No changes. Behaves as before.

## 4. Result

Successfully configured Dictionary Override to make the Description field mandatory only for Change Requests without affecting Incident and Problem records.
