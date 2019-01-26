### manipula.intersect(second, [comparer])

Method returns intersection between the current and given iterables.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param      | Type                                               | Default                              | Description                                                                                    |
| ---------- | -------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------- |
| second     | <code>Iterable&lt;any&gt;</code>                  |                                      | An iterable whose distinct elements that also appear in the current iterable will be returned. |
| [comparer] | [<code>EqualityComparer</code>](EqualityComparer) | <code>DefaultEqualityComparer</code> | An EqualityComparer to compare elements.                                                       |