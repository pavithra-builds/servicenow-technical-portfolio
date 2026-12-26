# Close Incident – ITIL Role Access

## Business Requirement
The **Close Incident** button should be visible only when:
- Incident State is **Resolved**.
- The logged-in user has the **itil** role.

## UI Action Condition

```javascript
current.getValue('state') == '6' && gs.hasRole('itil')
```

## UI Action Script

```javascript
current.state = 7; // Changes state to Closed
current.update(); // Saves the record
action.setRedirectURL(current); // Redirects to the current record
```

## State Values

| Value | Incident State |
|---|---|
| 6 | Resolved |
| 7 | Closed |

## Expected Output

1. Open an Incident record.
2. Change the Incident State to **Resolved**.
3. If the logged-in user has the **itil** role, the **Close Incident** button is visible.
4. Click the **Close Incident** button.
5. The Incident State changes to **Closed**.
6. The record is saved successfully.

## Access Testing

- **ITIL user:** Close Incident button is visible when the state is Resolved.
- **Non-ITIL user:** Close Incident button is not visible.
- **Other states:** Close Incident button is not visible.

**Result:** Only users with the ITIL role can close Resolved incidents using the Close Incident button.
