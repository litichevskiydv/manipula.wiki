<a name="GroupByOptions"></a>

## GroupByOptions : <code>Object</code>

**Kind**: global typedef  
**Properties**

| Name              | Type                                               | Default                              | Description                                                                 |
| ----------------- | -------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| [elementSelector] | [<code>selector</code>](selector)                 |                                      | Method for projecting element of the source iterable to element of a group. |
| [comparer]        | [<code>EqualityComparer</code>](EqualityComparer) | <code>DefaultEqualityComparer</code> | An EqualityComparer to compare keys.                                        |

<a name="Manipula+groupBy"></a>

### manipula.groupBy(keySelector, [options])

Method groups the elements of an iterable.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param       | Type                                                                                 | Description                                     |
| ----------- | ------------------------------------------------------------------------------------ | ----------------------------------------------- |
| keySelector | [<code>selector</code>](selector)                                                   | A function to extract the key for each element. |
| [options]   | [<code>GroupByOptions</code>](#GroupByOptions) \| [<code>selector</code>](#selector) | Grouping settings or groups elements selector.  |