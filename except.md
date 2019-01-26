### manipula.except(second, [comparer])

Method returns differences between current and given iterables.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param      | Type                                               | Default                              | Description                                                                                                                          |
| ---------- | -------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| second     | <code>Iterable&lt;any&gt;</code>                  |                                      | An iterable whose elements that also occur in the first iterable will cause those elements to be removed from the returned iterable. |
| [comparer] | [<code>EqualityComparer</code>](EqualityComparer) | <code>DefaultEqualityComparer</code> | An EqualityComparer to compare elements.                                                                                             |