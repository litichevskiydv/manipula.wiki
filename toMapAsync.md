<a name="ToMapOptions"></a>

## ToMapOptions : <code>Object</code>

**Kind**: global typedef  
**Properties**

| Name              | Type                                               | Default                              | Description                                                                 |
| ----------------- | -------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| [elementSelector] | [<code>selector</code>](selector)                 |                                      | Method for projecting element of the source iterable to element of a group. |
| [comparer]        | [<code>EqualityComparer</code>](EqualityComparer) | <code>DefaultEqualityComparer</code> | An EqualityComparer to compare keys.                                        |

<a name="Manipula+toMapAsync"></a>

### manipula.toMapAsync(keySelector, [options]) : <code>Promise&lt;HashMap&gt;</code>

Creates a HashMap from an iterable asynchronously.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param       | Type                                                                             | Description                                       |
| ----------- | -------------------------------------------------------------------------------- | ------------------------------------------------- |
| keySelector | [<code>selector</code>](selector)                                               | A function to extract a key from each element.    |
| [options]   | [<code>ToMapOptions</code>](#ToMapOptions) \| [<code>selector</code>](selector) | Convertation settings or HashMap values selector. |