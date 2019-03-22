### manipula.distinctBy(keySelector, [comparer])

Method returns distinct elements from an iterable, where "distinctness" is determined via a projection and the specified comparer.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param      | Type                                               | Default                              | Description                              |
| ---------- | -------------------------------------------------- | ------------------------------------ | ---------------------------------------- |
| keySelector | [<code>selector</code>](selector)      |                                             | A function to extract the key for each element. |
| [comparer] | [<code>EqualityComparer</code>](EqualityComparer) | <code>DefaultEqualityComparer</code> | An EqualityComparer to compare elements. |