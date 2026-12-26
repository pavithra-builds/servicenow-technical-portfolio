# Field Dictionary – ServiceNow

## 1. Field Style – Change Short Description Color

### Business Requirement
Change the Short Description field color to blue for the Incident table only.

### Hands-on Steps
1. Open **System UI → Field Styles**.
2. Click **New**.
3. Select Table: Incident.
4. Select Field Name: Short Description.
5. Enter the required style value for blue color.
6. Click **Submit**.

**Note:** Field Dictionary does not support styling, so Field Styles is used.

---

## 2. Field Style – Change Color Based on Description

### Business Requirement
When an Incident is created with the word "Server issue" in the Description field, automatically change the field color to red.

### Hands-on Steps
1. Open **System UI → Field Styles**.
2. Click **New**.
3. Select Table: Incident.
4. Select Field Name: Description.
5. Enter the value using the supported JavaScript condition:

```javascript
current.description
```

6. Configure the style to display red when the condition matches "Server issue".
7. Click **Submit**.

---

## 3. Adding Fields to Tables

### Business Requirement
The manager wants to add a new field called **Business Impact** to the Incident table to capture additional information.

### Hands-on Steps
1. Open the Incident table.
2. Navigate to its **Dictionary Entries**.
3. Click **New**.
4. Select the required field type.
5. Enter the Column Label: Business Impact.
6. Enter the Column Name.
7. Click **Submit**.
8. Open a new Incident record and check the newly created field.

**Expected Output:** Business Impact field is available on the Incident form.

---

## 4. Adding Choice Type to Fields

### Business Requirement
The manager wants to add an Environment field to the Incident table with dropdown choices.

### Hands-on Steps
1. Open the Incident table.
2. Navigate to **Dictionary Entries**.
3. Click **New**.
4. Select Type: Choice.
5. Enter Column Label: Environment.
6. Enter the Column Name.
7. Click **Submit**.
8. Open the Environment field in the Dictionary Entry.
9. Scroll down to the **Choices** related list.
10. Add the required choices.
11. Save the changes.
12. Open a new Incident record.

**Expected Output:** Environment field appears as a dropdown with the configured choices.

---

## 5. Hands-on Summary

| Topic | Practical Work |
|---|---|
| Field Style | Change Short Description color to Blue |
| Field Style | Change Description color to Red for Server issue |
| Adding Fields | Add Business Impact field to Incident |
| Choice Field | Add Environment dropdown to Incident |

---

**Result:** Successfully practiced Field Styles, adding new fields, and creating Choice fields in ServiceNow.
