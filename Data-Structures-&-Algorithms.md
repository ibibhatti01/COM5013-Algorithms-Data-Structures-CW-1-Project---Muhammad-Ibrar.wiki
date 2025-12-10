# Data Structures & Algorithms

This page lists the main data structures and techniques that the Contacts Management System uses.  
The goal is to show that you can choose the right option, be aware of how well it works, and understand the other options in connection to the project's needs.

---

## Types of Data Structures used

### Contact
A `Contact` object holds the name, email, phone number, and address of each contact.  
Using a class gives you a clear structure and keeps your data safe, which makes it easy to keep track of and change contact information.

---

### ContactBook
A Python dictionary called `ContactBook` keeps track of all your contacts:

```python
self._contacts_by_email: dict[str, Contact]
```

A hash map, or dictionary, is used because it lets you look up, add, and delete things very quickly.  
On average, it takes **O(1)** time to go to an element via key.  
Performance could only drop below **O(n)** in very odd circumstances where hash collisions happen, however this is very unlikely to happen in practice for the size of this project.

Emails are unique, which means they make great dictionary keys.

---

## Algorithms that were used

### 1. Search using Email
Direct dictionary lookup is used to search by email.  
This procedure is very fast, taking an average of **O(1)** time to finish since hash maps enable you access keys in constant time.  
This could only get close to **O(n)** if there were a lot of hash collisions, which is not possible for most datasets.

---

### 2. Search by name
When you search by name, the program looks through all of your stored contacts in a straight line.  
In the worst situation, the algorithm has to look at every contact, therefore its worst-case performance is **O(n)**.  
If the contact you want is towards the top of the list, the best case is **O(1)**.  
Linear search isn't the best algorithm, but it's fine for our situation because:

- the dataset is expected to be of moderate size  
- Searching by name is less common.
- Contact names are not unique identifiers, therefore hash-based lookup is less useful.  

---

### 3. Arranging Contacts
Python's built-in `sorted()` function, which uses the **Timsort** algorithm, sorts all contacts alphabetically when they are shown.  
Timsort works very well with real-world data and always runs quickly, usually in **O(n log n)** time.  
If the data is already partially organised, it might work more like **O(n)**.

It's fine to sort here since users expect contacts to be shown in alphabetical order so they can read them.

---

## Other Algorithms Added (For Comparison)

### Bubble Sort
You may also find Bubble Sort in `algorithms.py` for comparison and demonstration.  
It is an intentionally slow algorithm, having **O(n²)** performance in both the best and worst scenarios.  
Bubble Sort isn't used in the main program, but it helps show why more complicated algorithms like Timsort are better.

---

### Linear Search 
For tasks that can't be done with the email dictionary key, there is a general linear search method.  
It has **O(n)** performance, which is the same as the name search, because it has to look at each element.

—

## Other Options Considered

### A list that is sorted via binary search
A sorted list plus binary search would let you look up things in **O(log n)** time.  
But adding and removing things would entail moving things around, which would make these actions **O(n)**.  
This would not be useful for an app where users often add, update, and delete contacts.

---

### Balanced Trees (like AVL Tree) or Binary Search Trees (BST)
Balanced trees provide a predictable **O(log n)** performance for searching, adding, and deleting. Python doesn't have a built-in balanced tree structure, and adding one would make things more complicated than they need to be for a project of this size.

---

### List that isn't sorted
An unsorted list was chosen since it was easier.  
But searching, updating, and deleting things from an unsorted list are all **O(n)** operations, which are less efficient as the dataset gets bigger.  
This method also doesn't automatically make sure that email addresses are unique.

---

## Final Justification

The dictionary structure was selected for the following reasons:

- it works great in the real world  
- lets you look up information right away using email as a unique identifier - makes adding and removing items quick and easy
- meets the needs of the contacts app
- keeps things simple and avoids unnecessary complexity  

This structure, along with quick sorting and simple linear-search logic, provides the perfect balance of performance, clarity, and ease of maintaining for the project.
