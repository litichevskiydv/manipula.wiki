<a name="batchResultSelector"></a>

## batchResultSelector: <code>\*</code>

**Kind**: global typedef  
**Returns**: <code>\*</code> - Element transformation result.

| Param         | Type                | Description                     |
| ------------- | ------------------- | ------------------------------- |
| bucket        | <code>Manipula</code>     | Bucket elements.                |

### manipula.batch(size, [resultSelector])

Method batches the source iterable into sized buckets and applies a projection to each bucket.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param    | Type                                           | Description                                           |
| -------- | ---------------------------------------------- | ----------------------------------------------------- |
| size| <code>number</code> | Buket size.     |
| resultSelector| [<code>batchResultSelector</code>](#batchResultSelector) | The projection to apply to each bucket.     |