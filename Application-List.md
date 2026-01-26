

The application "List" contains tools for manipulating lists of XMOM objects, like sorting and filtering.

# Comparators

### base.list.comparator.SimpleComparator
Attribute "Field" contains the name of the XMOM attribute that will be used for comparison

### base.list.object.ListObjectComparator
Attribute "Fields" contains a list of XMOM attribute names that will be sequentially used for comparison.


# base.list.ListUtils

### Filter by Comparator
Filters a list of XMOM objects. A new List is created that contains the list objects that match the comparator.

### Sort
Sorts a list of XMOM objects according to the ordering provided by the comparator parameter.

### Sort with Criteria
Sorts a list of XMOM objects. Parameter "sortCriteria" is a list of objects of type base.list.SortCriterion. Each contains a fieldName attribute that configures the attribute names to compare sequentally, similarly to a base.list.object.ListObjectComparator; but SortCriterion is more versatile, since the attributes "NullFirst" and "Descending" allow to configure the order direction and treatment of null values.

### Intersection
* Input: ListA, ListB, Comparator
* Output is a list that contains only those elements of both lists that do match (according to the Comparator).

### Difference
* Input: Minuend, Subtrahend, Comparator
* Output is a list that contains only those elements of the list "Minuend" that do NOT match (according to the Comparator) an element in list "Subtrahend".


### Unique
For each group of list objects that match with each other, according to the comparator, appears only one object in the result.

### Not Unique
Result contains contains all the list objects that have one or more matching object in the list, according to the comparator.




