# Business Rules – Before, After, Async & Display

## 1. Overview

A Business Rule is a server-side JavaScript that automatically executes when a record is inserted, updated, deleted, or displayed based on its configuration.

## 2. Types of Business Rules

| Type | Purpose | Example |
|---|---|---|
| Before | Executes before the record is saved. | Set priority to P1 |
| After | Executes after the record is saved. | Update related records |
| Async | Executes in the background after the record is saved. | Background processing |
| Display | Executes when a form is opened. | Display a welcome message |

## 3. Hands-on Practiced

### 3.1 Before Business Rule – Auto Populate Short Description

**Business Requirement:**

When the Incident category is Hardware, automatically populate the Short Description.

**Condition:**
- Category = Hardware

**Script:**

```javascript
(function executeRule(current, previous) {

    if (current.category == 'hardware') {
        current.short_description = 'Hardware Failure';
    }

})(current, previous);
```

**Expected Output:**

When a new Incident is created with the Hardware category, the Short Description is automatically populated as Hardware Failure.

### 3.2 After Business Rule – Display Warning in System Log

**Business Requirement:**

After a task is created, display an informational warning message in the system log.

**Script:**

```javascript
(function executeRule(current, previous) {

    gs.warn('Medium priority ticket needs attention. Service request: ' + current.number);

})(current, previous);
```

**Expected Output:**

After the task is created, a warning message appears in the System Log.

Example:

`Medium priority ticket needs attention. Service request: SCTASK0010004`

### 3.3 Async Business Rule – Log Incident Error Message

**Business Requirement:**

Execute a background process and write an error message in the system log for an incident.

**Script:**

```javascript
(function executeRule(current, previous) {

    gs.error('Incident requires attention: ' + current.number);

})(current, previous);
```

**Expected Output:**

The error message is recorded in the System Log after the background process executes.

### 3.4 Display Business Rule – Welcome Message

**Business Requirement:**

When a user opens an existing Incident record, prepare a welcome message and pass it to the client side.

**Script:**

```javascript
(function executeRule(current, previous) {

    g_scratchpad.message = 'Welcome to my PDI Incident Management';

})(current, previous);
```

**Expected Output:**

The welcome message is prepared when the Incident form loads.

**Note:** `g_scratchpad` passes information from the server-side Display Business Rule to client-side scripts. A Client Script can use this value to display the message on the form.

## 4. Important Learning

- Business Rules execute server-side JavaScript.
- Before rules run before saving a record.
- After rules run after saving a record.
- Async rules run in the background.
- Display rules prepare information when a form loads.
- `gs` is a ServiceNow server-side API used to access platform functionality, such as logging messages.
- `g_scratchpad` passes information from server-side scripts to client-side scripts.

## 5. Outcome

Successfully created and tested all four types of Business Rules:

1. Before Business Rule – Auto-populated Short Description.
2. After Business Rule – Logged a warning message.
3. Async Business Rule – Logged an error message.
4. Display Business Rule – Prepared a welcome message using `g_scratchpad`.
