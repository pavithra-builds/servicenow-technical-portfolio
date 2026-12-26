# Change Incident State to In Progress

## Business Requirement
When the user clicks the **In Progress** button on an Incident record, the Incident State should change to **In Progress**.

## UI Action Script

```javascript
current.state = 2; // Changes state to In Progress
current.update(); // Saves the record
action.setRedirectURL(current); // Redirects to the current record
```

## State Values

| Value | Incident State |
|---|---|
| 2 | In Progress |
| 6 | On Hold |

## Expected Output

1. Open an Incident record.
2. Click the **In Progress** button.
3. The Incident State changes to **In Progress**.
4. The record is saved successfully.
5. The user is redirected to the updated Incident record.

**Result:** Clicking the button automatically changes the Incident State to **In Progress**.
