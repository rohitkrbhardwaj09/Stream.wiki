## [1. Introduction to Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams)

* [What is a Stream?](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-what-is-a-stream)

* [Stream vs Collection](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-stream-vs-collection)

* [Internal vs External Iteration](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-internal-vs-external-iteration)

## 2. [Stream Creation](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation)
* [From Collections](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-21-stream-from-collections)

* [From Arrays](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-22-stream-from-arrays)

* [From Values](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-23-stream-from-values)

* [Infinite Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-24-infinite-streams) (Stream.iterate(), Stream.generate())

## [3. Stream Operations](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-3-stream-operations)
Streams support two types of operations:

### [A. Intermediate Operations](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-a-intermediate-operations-lazy) (lazy)
* [filter()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-1-filter)

* [map()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-2-map)

* [flatMap()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-3-flatmap)

* [distinct()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-4-distinct)

* [sorted() and custom sorting](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-5-sorted)

* [peek() (for debugging)](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-6-peek)

* [limit() and skip()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-7-limit-and-skip)

### [B. Terminal Operations (eager)](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-b-terminal-operations-eager)
* [forEach()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-1-foreach)

* [toArray()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-2-toarray)

* [collect() (with Collectors)](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-3-collect)

* [reduce()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-4-reduce)

* [count()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-5-count)

* [min() and max()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-6-min-and-max)

* [anyMatch(), allMatch(), noneMatch()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-7-anymatch-allmatch-nonematch)

* [findFirst(), findAny()](https://github.com/rohitkrbhardwaj09/Stream/wiki/3.-Stream-Operations#-8-findfirst-and-findany)

## 4. Collectors and Collect()
* [Collecting to List, Set, Map](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-1-collecting-to-list-set-map)

* [joining()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-joining), [counting()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-counting), [summarizing](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-summarizing-int-double-long)

* [groupingBy()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-3-groupingby), [partitioningBy()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-4-partitioningby)

* [Custom collector](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-5-custom-collector-advanced)

## 5. Primitive Streams
* [IntStream, LongStream, DoubleStream](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-1-intstream-longstream-doublestream)

* [Boxing and Unboxing](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-2-boxing-and-unboxing)

* [Range methods (range(), rangeClosed())](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-3-range-vs-rangeclosed)

## 6. Stream Pipeline Concepts
* [Lazy Evaluation](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-1-lazy-evaluation)
* [Short-circuiting](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-2-short-circuiting)

* [Stateless vs Stateful Operations](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-3-stateless-vs-stateful-operations)

## 7. Parallel Streams
* When and how to use

* Performance considerations

* Caveats

## 8. Best Practices & Real-World Use Cases
* Stream vs Loop: when to use

* Common mistakes

* Using streams in data transformation, file processing, etc.

## 9. Optional with Streams
* How Optional fits in

* Combining Optional and Stream

## 10. Debugging Streams
* Using peek()

* IDE breakpoints & logging

## 11. Advanced Topics (Optional but Useful)
* Custom Collector

* Stream.Builder

* Spliterator (if curious about internal mechanics)
