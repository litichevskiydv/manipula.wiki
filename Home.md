<a name="Manipula"></a>

## Manipula

Class providing LINQ functionality

**Kind**: global class

- [Manipula](#Manipula)
  - _instance_
    - [.select(selector)](select)
    - [.selectMany(selector)](selectMany)
    - [.where(predicate)](where)
    - [.concat(second)](concat)
    - [.append(element)](append)
    - [.prepend(element)](prepend)
    - [.skip(count)](skip)
    - [.take(count)](take)
    - [.skipWhile(predicate)](skipWhile)
    - [.takeWhile(predicate)](takeWhile)
    - [.skipLast(count)](skipLast)
    - [.takeLast(count)](takeLast)
    - [.reverse()](reverse)
    - [.distinct([comparer])](distinct)
    - [.except(second, [comparer])](except)
    - [.intersect(second, [comparer])](intersect)
    - [.union(second, [comparer])](union)
    - [.groupBy(keySelector, [options])](groupBy)
    - [.orderBy(keySelector, [compareFunction])](orderBy)
    - [.orderByDescending(keySelector, [compareFunction])](orderByDescending)
    - [.count([predicate])](count) : <code>number</code>
    - [.first([predicate])](first)
    - [.firstOrDefault([predicate])](firstOrDefault)
    - [.last([predicate])](last)
    - [.lastOrDefault([predicate])](lastOrDefault)
    - [.single([predicate])](single)
    - [.singleOrDefault([predicate])](singleOrDefault)
    - [.any([predicate])](any) : <code>boolean</code>
    - [.all(predicate)](all) : <code>boolean</code>
    - [.contains(value, [comparer])](contains) : <code>boolean</code>
	- [.thenBy(keySelector, [compareFunction])](thenBy)
    - [.thenByDescending(keySelector, [compareFunction])](thenByDescending)
    - [.toArray()](toArray) : <code>Array&lt;any&gt;</code>
    - [.toSet([comparer])](toSet) : <code>HashSet</code>
    - [.toMap(keySelector, [options])](toMap) : <code>HashMap</code>
    - [.elementAt(index)](elementAt)
    - [.elementAtOrDefault(index)](elementAtOrDefault)
    - [.aggregate(accumulatorInitialValue, aggregateFunction)](aggregate)
    - [.min([selector])](min)
    - [.max([selector])](max)
    - [.sum([selector])](sum)
    - [.average([selector])](average)
    - [.sequenceEqual(second, [comparer])](sequenceEqual) : <code>boolean</code>
  - _static_
    - [.from(source)](from)
    - [.range(start, count)](range)
    - [.repeat(element, count)](repeat)