<a name="selectSelector"></a>

## selectSelector : <code>\*</code>

**Kind**: global typedef  
**Returns**: <code>\*</code> - Element transformation result.

| Param         | Type                | Description                     |
| ------------- | ------------------- | ------------------------------- |
| element       | <code>\*</code>     | The element of an iterable.     |
| elementNumber | <code>number</code> | Number of the iterable element. |

### manipula.select(selector)

Method projects each element of an iterable into new form.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param    | Type                                           | Description                                           |
| -------- | ---------------------------------------------- | ----------------------------------------------------- |
| selector | [<code>selectSelector</code>](#selectSelector) | A transform function to apply to each source element. |