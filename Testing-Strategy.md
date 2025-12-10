# Plan for Testing

This page explains how the Contacts Management System was tested to make sure it worked and was strong.  
Testing makes sure that all of the primary features work as they should and that edge cases are handled correctly.

---

## Test Types Conducted

### 1. Tests of empty structures
These tests make sure that the contact list works correctly when it doesn't have any entries:

- Looking for an empty "ContactBook"
- Showing contacts when there are none
- Trying to delete a contact that doesn't exist  

This measure ensures the program's stability in the absence of input or under minimal input conditions.

---

### 2. Tests of Basic Functionality
The `tests.py` script has checks for:

- Adding new contacts
- Getting contacts back
- Changing contacts that are already there
- Deleting contacts  
- Searching by name and email  

These tests check the basic functions that the application needs to work properly.

---

### 3. Tests for Duplicates and Errors
To make sure it's strong:

- Stopping duplicate emails
- Updating a contact that doesn't exist  
- Deleting a contact that doesn't exist  

These tests show that the system gives the right feedback and that invalid operations don't break it.

---

### 4. Tests for sorting and ordering
These tests make sure that:

- Contacts are shown in sequence from A to Z
- The sorting behaviour stays the same even after many changes or additions  

For a decent user experience and correct algorithms, sorting must be accurate.

---

### 5. Testing on a Large Dataset (Planned Extension)
A future improvement will include making **hundreds or thousands** of test contacts to check:

- Speed of bulk introduction  
- How well it sorts
- How well it searches (by email or name)

This will enable the observation of Big-O behaviour in real-world scenarios and offer more detailed performance insights.

---

## How to Conduct Tests

Type and run the following command:

```bash
python tests.py
```

If all goes well, all testing will finish without any problems.

As the program expands, it's easy to add more tests, which is an excellent way to keep improving and a good way to do the development of software.