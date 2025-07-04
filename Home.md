## [1. Introduction to Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams)

* [What is a Stream?](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-what-is-a-stream)

* [Stream vs Collection](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-stream-vs-collection)

* [Internal vs External Iteration](https://github.com/rohitkrbhardwaj09/Stream/wiki/1.-Introduction-to-Streams#-internal-vs-external-iteration)

## 2. [Stream Creation](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation)
* [From Collections](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-21-stream-from-collections)

* [From Arrays](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-22-stream-from-arrays)

* [From Values](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-23-stream-from-values)

* [Infinite Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki/2.-Stream-Creation#-24-infinite-streams) (Stream.iterate(), Stream.generate())

## 3. Stream Operations
Streams support two types of operations:

### A. Intermediate Operations (lazy)
* filter()

* map()

* flatMap()

* distinct()

* sorted() and custom sorting

* peek() (for debugging)

* limit() and skip()

### B. Terminal Operations (eager)
* forEach()

* toArray()

* collect() (with Collectors)

* reduce()

* count()

* min() and max()

* anyMatch(), allMatch(), noneMatch()

* findFirst(), findAny()

## 4. Collectors and Collect()
* Collecting to List, Set, Map

* joining(), counting(), summarizing

* groupingBy(), partitioningBy()

* Custom collector

## 5. Primitive Streams
* IntStream, LongStream, DoubleStream

* Boxing and Unboxing

* Range methods (range(), rangeClosed())

## 6. Stream Pipeline Concepts
* Lazy Evaluation

* Short-circuiting

* Stateless vs Stateful Operations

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
