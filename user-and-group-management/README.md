# User and Group Management – ServiceNow

## 1. Hands-on Scenario

Practiced creating users, groups, assigning roles, and understanding role inheritance in ServiceNow.

## 2. Hands-on Steps

### Step 1: Create Users
Created the following users:
- Pavithra Bee
- Rahul Bee

### Step 2: Create Group
Created a group named:
- TechDev Support

### Step 3: Assign Users to Group
Added Pavithra Bee and Rahul Bee as members of the TechDev Support group.

### Step 4: Assign Roles
Assigned the **ITIL** role to the users.

## 3. Role Inheritance

### Observation
In Pavithra Bee's user account, I observed:
- 32 roles
- 1 additional group that I had not manually assigned.

### Understanding
- A user receives roles from the groups they belong to.
- A group can contain multiple roles.
- A role can also contain other roles.
- Therefore, users may receive inherited roles automatically.

**Role Inheritance Flow:**

User → Member of Group → Group Has Role → Role Contains Other Roles

## 4. Conditional Script Writer Group

### Observation
I found the **Conditional Script Writer** group in the user account.

### Understanding
- It provides an additional security layer for users working with script fields.
- Members receive the `snc_required` script writer permission role.
- ServiceNow can automatically add eligible users to this group through auto-assignment.
- Auto-assignment can add new internal users who have a functional role.

**Note:** This is a separate security-related group, not simply a result of normal group role inheritance.

## 5. Hands-on Summary

| Topic | Practical Work |
|---|---|
| User Creation | Created Pavithra Bee and Rahul Bee |
| Group Creation | Created TechDev Support |
| Group Membership | Assigned users to the group |
| Role Assignment | Assigned ITIL roles |
| Role Inheritance | Observed inherited roles |
| Conditional Script Writer | Observed additional script-writing permissions |

## 6. Result

Successfully practiced User and Group Management, ITIL role assignment, role inheritance, and Conditional Script Writer group concepts in ServiceNow.
