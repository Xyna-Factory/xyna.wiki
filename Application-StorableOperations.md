
The "StorableOperations" application contains tools to validate that a Storable Query (see [[Storable]]) did not return multiple objects.

## xint.listoperations.EnsureNoneOrSingleStorable
Throws exception unless the input list is empty or contains exactly one storable object.
Returns the single storable object or null, if the list is empty.

## xint.listoperations.EnsureSingleStorable
Throws exception unless the input list contains exactly one storable object. Returns the single storable object.

