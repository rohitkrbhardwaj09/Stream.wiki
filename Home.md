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

## [4. Collectors and Collect()](https://github.com/rohitkrbhardwaj09/Stream/wiki/004.-Collectors-and-Collect()#-4-collectors-and-collect)
* [Collecting to List, Set, Map](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-1-collecting-to-list-set-map)

* [joining()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-joining), [counting()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-counting), [summarizing](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-summarizing-int-double-long)

* [groupingBy()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-3-groupingby), [partitioningBy()](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-4-partitioningby)

* [Custom collector](https://github.com/rohitkrbhardwaj09/Stream/wiki/4.-Collectors-and-Collect()#-5-custom-collector-advanced)

## [5. Primitive Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/005.-Primitive-Streams#-5-primitive-streams)
* [IntStream, LongStream, DoubleStream](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-1-intstream-longstream-doublestream)

* [Boxing and Unboxing](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-2-boxing-and-unboxing)

* [Range methods (range(), rangeClosed())](https://github.com/rohitkrbhardwaj09/Stream/wiki/5.-Primitive-Streams#-3-range-vs-rangeclosed)

## [6. Stream Pipeline Concepts](https://github.com/rohitkrbhardwaj09/Stream/wiki/006.-Stream-Pipeline-Concepts)
* [Lazy Evaluation](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-1-lazy-evaluation)
* [Short-circuiting](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-2-short-circuiting)

* [Stateless vs Stateful Operations](https://github.com/rohitkrbhardwaj09/Stream/wiki/6.-Stream-Pipeline-Concepts#-3-stateless-vs-stateful-operations)

## [7. Parallel Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/007.-Parallel-Streams#-7-parallel-streams)
* [When and how to use](https://github.com/rohitkrbhardwaj09/Stream/wiki/7.-Parallel-Streams#-what-is-a-parallel-stream)

* [Performance considerations](https://github.com/rohitkrbhardwaj09/Stream/wiki/7.-Parallel-Streams#-how-to-create-a-parallel-stream)

* [Caveats](https://github.com/rohitkrbhardwaj09/Stream/wiki/7.-Parallel-Streams#-caveats-and-gotchas)

## [8. Best Practices & Real-World Use Cases](https://github.com/rohitkrbhardwaj09/Stream/wiki/8.-Best-Practices-&-Real%E2%80%90World-Use-Cases#-8-best-practices--real-world-use-cases)
* [Stream vs Loop: when to use](https://github.com/rohitkrbhardwaj09/Stream/wiki/8.-Best-Practices-&-Real%E2%80%90World-Use-Cases#-stream-vs-loop-when-to-use-what)

* [Common mistakes](https://github.com/rohitkrbhardwaj09/Stream/wiki/8.-Best-Practices-&-Real%E2%80%90World-Use-Cases#-common-mistakes-to-avoid)

* [Using streams in data transformation, file processing, etc](https://github.com/rohitkrbhardwaj09/Stream/wiki/8.-Best-Practices-&-Real%E2%80%90World-Use-Cases#-real-world-use-cases)

## [9. Optional with Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/009.-Optional-with-Streams#-9-optional-with-streams)
* [How Optional fits in](https://github.com/rohitkrbhardwaj09/Stream/wiki/9.-Optional-with-Streams#-how-optional-fits-in-with-streams)

* [Combining Optional and Stream](https://github.com/rohitkrbhardwaj09/Stream/wiki/9.-Optional-with-Streams#-optional--stream)

## [10. Debugging Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/010.-Debugging-Streams#-10-debugging-streams)
* [Using peek()](https://github.com/rohitkrbhardwaj09/Stream/wiki/10.-Debugging-Streams#-1-using-peek-for-debugging)

* [IDE breakpoints & logging](https://github.com/rohitkrbhardwaj09/Stream/wiki/10.-Debugging-Streams#-2-ide-debugging-techniques)

## [11. Advanced Topics (Optional but Useful)](https://github.com/rohitkrbhardwaj09/Stream/wiki/011.-Advanced-Topics-(Optional-but-Useful)#-011-advanced-topics-optional-but-useful)
* [Custom Collector](https://github.com/rohitkrbhardwaj09/Stream/wiki/011.-Advanced-Topics-(Optional-but-Useful)#-1-custom-collector)

* [Stream.Builder](https://github.com/rohitkrbhardwaj09/Stream/wiki/011.-Advanced-Topics-(Optional-but-Useful)#-2-streambuilder)

* [Spliterator (if curious about internal mechanics)](https://github.com/rohitkrbhardwaj09/Stream/wiki/011.-Advanced-Topics-(Optional-but-Useful)#-3-spliterator-for-internal-mechanics)
