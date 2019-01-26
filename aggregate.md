<a name="aggregateFunction"></a>

## aggregateFunction : <code>\*</code>

**Kind**: global typedef  
**Returns**: <code>\*</code> - New accumulator value.

| Param         | Type                | Description                     |
| ------------- | ------------------- | ------------------------------- |
| accumulator   | <code>\*</code>     | Current accumulator value.      |
| element       | <code>\*</code>     | The element of an iterable.     |
| elementNumber | <code>number</code> | Number of the iterable element. |

<a name="Manipula+aggregate"></a>

### manipula.aggregate(accumulatorInitialValue, aggregateFunction)

Method applies an accumulator function over an iterable.

**Kind**: instance method of [<code>Manipula</code>](Home)

| Param                   | Type                                                 | Description                                            |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| accumulatorInitialValue | <code>\*</code>                                      | The initial accumulator value.                         |
| aggregateFunction       | [<code>aggregateFunction</code>](#aggregateFunction) | An accumulator function to be invoked on each element. |