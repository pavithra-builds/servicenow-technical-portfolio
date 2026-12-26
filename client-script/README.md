# Client Script – ServiceNow

## 1. Overview

Client Script is JavaScript that runs on the user's browser (client side) to control ServiceNow forms.

**Purpose:**
- Display messages on forms.
- Make fields mandatory or read-only.
- Show or hide fields.
- Set and clear field values.
- Validate user input.
- Control form submission.

**API Used:** `g_form` – Used to interact with form fields.

---

## 2. Types of Client Scripts

### 1. onLoad

**Runs when the form loads.**

**Hands-on: Display Welcome Message**

```javascript
function onLoad() {
    alert(g_scratchpad.message);
}
```

### 2. onChange

**Runs when a field value changes.**

**Hands-on: Display Message When Category Changes**

```javascript
function onChange(control, oldValue, newValue, isLoading, isTemplate) {

    if (newValue === 'hardware') {
        alert('You selected the network category');
    }
}
```

**Expected Output:** When the employee selects Hardware, a message is displayed.

### 3. onSubmit

**Runs when the user submits the form.**

**Hands-on: Validate Short Description**

**Requirement:** Prevent form submission if Short Description contains fewer than 10 characters.

```javascript
function onSubmit() {

    var description = g_form.getValue('short_description');

    if (description.length < 10) {
        alert('Please enter at least 10 characters');
        return false;
    }

    return true;
}
```

**Expected Output:**
- Less than 10 characters → Submission is stopped.
- 10 or more characters → Form is submitted.

### 4. onCellEdit

**Runs when fields are edited in List View.**

**Callback(true):** Allows the edit.

**Callback(false):** Cancels the edit.

**Hands-on: Display Message When Impact Changes to Critical**

```javascript
function onCellEdit(sysIDs, table, oldValues, newValue, callback) {

    if (newValue == '1') {
        alert('Impact changed to Critical');
    }

    callback(true);
}
```

---

## 3. Client Script Also Do

| Function | Real-time Example |
|---|---|
| Make fields mandatory | Make Assignment Group mandatory |
| Make fields read-only | Prevent users from editing Priority |
| Show/Hide fields | Show Resolution Notes when State is Resolved |
| Display messages | Show a warning when Priority is Critical |
| Set field values | Automatically populate a field |
| Clear field values | Clear Assigned To when Assignment Group changes |
| Validate user input | Prevent submission if required conditions aren't met |
| Control form submission | Stop users from submitting invalid information |
| React to field changes | Perform an action when Category changes |
| Control list editing | Validate changes made through List Editing |

---

## 4. Important Note

**Reverse if false:** Changes the condition result from True to False or False to True.

---

## 5. Hands-on Summary

| Client Script Type | When It Runs | Hands-on Practiced |
|---|---|---|
| onLoad | When the form loads | Display Welcome Message |
| onChange | When a field value changes | Display message when Category changes |
| onSubmit | When the form is submitted | Validate Short Description |
| onCellEdit | When a field is edited in List View | Display message when Impact changes |

---

**Result:** Practiced all four types of Client Scripts in ServiceNow using JavaScript and the `g_form` API.
