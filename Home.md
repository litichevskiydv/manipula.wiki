<a name="Manipula"></a>

## Manipula

Class providing LINQ functionality

**Kind**: global class

- [Manipula](#Manipula)
  - _instance_
    - [.aggregate(accumulatorInitialValue, aggregateFunction)](aggregate)
    - [.all(predicate)](all) : <code>boolean</code>
    - [.any([predicate])](any) : <code>boolean</code>
    - [.append(element)](append)
    - [.average([selector])](average)
    - [.concat(second)](concat)
    - [.contains(value, [comparer])](contains) : <code>boolean</code>
    - [.count([predicate])](count) : <code>number</code>
    - [.distinct([comparer])](distinct)
    - [.distinctBy(keySelector, [comparer])](distinctBy)
    - [.elementAt(index)](elementAt)
    - [.elementAtOrDefault(index)](elementAtOrDefault)
    - [.except(second, [comparer])](except)
    - [.first([predicate])](first)
    - [.firstOrDefault([predicate])](firstOrDefault)
    - [.groupBy(keySelector, [options])](groupBy)
    - [.intersect(second, [comparer])](intersect)
    - [.last([predicate])](last)
    - [.lastOrDefault([predicate])](lastOrDefault)
    - [.max([selector])](max)
    - [.min([selector])](min)
    - [.orderBy(keySelector, [compareFunction])](orderBy)
    - [.orderByDescending(keySelector, [compareFunction])](orderByDescending)
    - [.prepend(element)](prepend)
    - [.reverse()](reverse)
    - [.select(selector)](select)
    - [.selectMany(selector)](selectMany)
    - [.sequenceEqual(second, [comparer])](sequenceEqual) : <code>boolean</code>
    - [.single([predicate])](single)
    - [.singleOrDefault([predicate])](singleOrDefault)
    - [.skip(count)](skip)
    - [.skipLast(count)](skipLast)
    - [.skipWhile(predicate)](skipWhile)
    - [.sum([selector])](sum)
    - [.take(count)](take)
    - [.takeLast(count)](takeLast)
    - [.takeWhile(predicate)](takeWhile)
    - [.thenBy(keySelector, [compareFunction])](thenBy)
    - [.thenByDescending(keySelector, [compareFunction])](thenByDescending)
    - [.toArray()](toArray) : <code>Array&lt;any&gt;</code>
    - [.toMap(keySelector, [options])](toMap) : <code>HashMap</code>
    - [.toSet([comparer])](toSet) : <code>HashSet</code>
    - [.union(second, [comparer])](union)
    - [.where(predicate)](where)
  - _static_
    - [.from(source)](from)
    - [.range(start, count)](range)
    - [.repeat(element, count)](repeat)