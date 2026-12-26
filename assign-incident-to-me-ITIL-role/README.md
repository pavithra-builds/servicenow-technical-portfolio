# Assign Incident to Me – ITIL Role

## Business Requirement
The **Assign to Me** button should be visible only when:
- The **Assigned to** field is empty.
- The logged-in user has the **itil** role.

When the user clicks the button, the Incident should be assigned to the logged-in user.

## UI Action Condition

```javascript
current.assigned_to.nil() && gs.hasRole('itil')
```

## UI Action Script

```javascript
current.assigned_to = gs.getUserID(); // Assigns to logged-in user
current.update(); // Saves the record
action.setRedirectURL(current); // Redirects to current record
```

## Expected Output

1. Open an Incident record where **Assigned to** is empty.
2. Log in with a user who has the **itil** role.
3. The **Assign to Me** button is visible.
4. Click the button.
5. The **Assigned to** field is automatically updated with the logged-in user's name.
6. The record is saved successfully.

## Access Testing

- **ITIL user + Empty Assigned to:** Button is visible.
- **Non-ITIL user:** Button is not visible.
- **Assigned to already contains a user:** Button is not visible.

**Result:** Only ITIL users can assign unassigned incidents to themselves using the Assign to Me button.
