<a name="selectManySelector"></a>

## selectManySelector : <code>Iterable&lt;any&gt;</code>

**Kind**: global typedef  
**Returns**: <code>Iterable&lt;any&gt;</code> - Element transformation result.

| Param         | Type                | Description                     |
| ------------- | ------------------- | ------------------------------- |
| element       | <code>\*</code>     | The element of an iterable.     |
| elementNumber | <code>number</code> | Number of the iterable element. |

### manipula.selectMany(selector)

Method projects each element of an iterable into new Iterable<any> and flattens the resulting iterables into one iterable.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param    | Type                                                   | Description                                           |
| -------- | ------------------------------------------------------ | ----------------------------------------------------- |
| selector | [<code>selectManySelector</code>](#selectManySelector) | A transform function to apply to each source element. |