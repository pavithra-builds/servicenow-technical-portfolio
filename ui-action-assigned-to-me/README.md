# UI Action - Assigned to Me

## Purpose
Automatically assign the current Incident to the logged-in user.

## Hands-on
Created a UI Action named **Assigned to Me** on the Incident table.

## Script

```javascript
current.assigned_to = gs.getUserID();
current.update();
action.setRedirectURL(current);
```

## Script Explanation
- `current.assigned_to = gs.getUserID();` – Assigns the incident to the currently logged-in user.
- `current.update();` – Saves the updated incident record.
- `action.setRedirectURL(current);` – Redirects back to the same incident record.

## Expected Output
When the agent clicks **Assigned to Me**, the incident is automatically assigned to the logged-in user.

**Result:** UI Action worked successfully.
