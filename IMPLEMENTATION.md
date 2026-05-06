# Web Crawler — Implementation Guide

This document describes the task, the design decisions, and the step-by-step
changes made to convert the legacy single-threaded crawler into a
concurrent, configurable, profiled web crawler.

---

## 1. Task Overview

The starter project is a partial web crawler. The objective is to implement
the missing pieces so that the crawler:

1. Loads configuration from a JSON file (Jackson).
2. Crawls web pages in parallel using `ForkJoinPool`.
3. Respects a configurable `timeoutSeconds` deadline.
4. Tracks visited URLs in a thread-safe set so a URL is never visited twice.
5. Aggregates word counts thread-safely.
6. Sorts the top-N most popular words using only the Stream API.
7. Writes the crawl result and profile data to JSON / text files (or stdout).
8. Profiles methods annotated with `@Profiled` via a JDK dynamic proxy
   (`java.lang.reflect.Proxy` + `InvocationHandler`).

The work is split across the four submission sections from
`Section 1 Basic Functionality.txt`:

- **Section 1** — Basic functionality, dynamic proxy, timeout.
- **Section 2** — Parallelism & synchronization.
- **Section 3** — File I/O for config and result.
- **Section 4** — Functional sort + dependency injection.

---

## 2. Project Layout

```
starter/webcrawler/
├── pom.xml                              # Maven (Java 17 release target)
└── src/
    ├── main/java/com/udacity/webcrawler/
    │   ├── ParallelWebCrawler.java          ← implemented
    │   ├── SequentialWebCrawler.java        (reference impl, unchanged)
    │   ├── WebCrawler.java
    │   ├── WebCrawlerModule.java            (Guice wiring)
    │   ├── WordCounts.java                  ← reimplemented with Streams
    │   ├── json/
    │   │   ├── ConfigurationLoader.java     ← implemented
    │   │   ├── CrawlResultWriter.java       ← implemented
    │   │   ├── CrawlerConfiguration.java    ← Jackson annotations added
    │   │   └── CrawlResult.java
    │   ├── main/
    │   │   ├── WebCrawlerMain.java          ← implemented stdout/file branches
    │   │   └── config/sample_config.json
    │   ├── parser/                          (unchanged)
    │   └── profiler/
    │       ├── ProfilerImpl.java            ← implemented wrap + writeData(Path)
    │       ├── ProfilingMethodInterceptor.java ← implemented
    │       └── ProfilingState.java
    └── test/java/...
```

---

## 3. Step-by-step Implementation

### Step 1 — `ConfigurationLoader.java` (Section 3)

Goal: parse a JSON config file into a `CrawlerConfiguration`.

- `load()` opens a `BufferedReader` via `Files.newBufferedReader(path)`
  inside a **try-with-resources** block, then delegates to `read(reader)`.
- `read(Reader)` uses Jackson's `ObjectMapper.readValue(reader,
  CrawlerConfiguration.Builder.class)` and calls `.build()` on the result.
- `JsonParser.Feature.AUTO_CLOSE_SOURCE` is **disabled** so Jackson does
  not close a reader the caller still owns (the test asserts
  `reader.ready()` after `read()`).

### Step 2 — `CrawlerConfiguration.java` Jackson hints

`Builder` exposes `addStartPages(String...)`, `addIgnoredUrls(String...)`,
and `addIgnoredWords(String...)`. Jackson's default `set`-prefix detection
won't find these `add` methods, so each got a `@JsonProperty("…")`
annotation tying it to the JSON field name.

The remaining `setXxx` methods (parallelism, maxDepth, timeoutSeconds,
popularWordCount, profileOutputPath, resultPath, implementationOverride)
are picked up automatically by Jackson.

### Step 3 — `CrawlResultWriter.java` (Section 3)

- `write(Writer)` uses `ObjectMapper.writeValue(writer, result)` with
  `JsonGenerator.Feature.AUTO_CLOSE_TARGET` **disabled**.
- `write(Path)` opens a `BufferedWriter` with
  `StandardOpenOption.CREATE, StandardOpenOption.APPEND` inside a
  try-with-resources block and delegates to `write(Writer)`.

### Step 4 — `ProfilingMethodInterceptor.java` (Section 1)

Implements `InvocationHandler#invoke`. Constructor takes the `Clock`,
the wrapped delegate, and the shared `ProfilingState`.

Key behaviors:

- If `method.getDeclaringClass().equals(Object.class)` (e.g. `equals`,
  `hashCode`, `toString`) — bypass profiling and forward straight to the
  delegate. This is required by the rubric's Object#equals rule and by
  `ProfilerImplTest#testEquals`/`testToString`.
- For other methods, check `method.getAnnotation(Profiled.class) != null`.
  When profiled, capture `clock.instant()` before invocation and record
  the elapsed `Duration` in a `try { … } finally { … }` block so timing
  is recorded even if the method throws.
- On `InvocationTargetException`, rethrow `e.getCause()` so the original
  exception type is preserved (no `UndeclaredThrowableException`).
- On `IllegalAccessException`, wrap in a `RuntimeException` (per rubric:
  "you must handle it explicitly").
- The signature is `throws Throwable` so checked exceptions thrown by
  the delegate propagate untouched.

### Step 5 — `ProfilerImpl.java` (Section 1)

- `wrap(Class<T>, T delegate)`:
  1. Reflectively scan `klass.getDeclaredMethods()`. If none are
     annotated `@Profiled`, throw `IllegalArgumentException`
     (matches `ProfilerImplTest#delegateHasNoMethodsAnnotated`).
  2. Build a `ProfilingMethodInterceptor` with the clock, delegate, and
     shared `ProfilingState`.
  3. Return `Proxy.newProxyInstance(klass.getClassLoader(),
     new Class<?>[]{klass}, handler)`.
- `writeData(Path)` opens a `BufferedWriter` with
  `CREATE, APPEND` in try-with-resources, then calls the existing
  `writeData(Writer)` overload.

### Step 6 — `ParallelWebCrawler.java` (Section 2)

Constructor was extended (still using `@Inject`) to receive
`PageParserFactory`, `@MaxDepth int`, and `@IgnoredUrls List<Pattern>`.
The Guice bindings for these already exist in `WebCrawlerModule`.

Crawl flow:

1. Compute `Instant deadline = clock.instant().plus(timeout)`.
2. Use `ConcurrentHashMap.newKeySet()` for `visitedUrls` (atomic add).
3. Use `ConcurrentHashMap<String,Integer>` for `counts`, updated via
   `counts.compute(key, (k, v) -> …)` (atomic per-key merge).
4. For each starting URL, submit a `CrawlTask` (a `RecursiveAction`) to
   the `ForkJoinPool`.

Inside `CrawlTask#compute`:

- Bail out if `maxDepth == 0` or `clock.instant().isAfter(deadline)`.
- Bail out if the URL matches any `ignoredUrls` pattern.
- Try `visitedUrls.add(url)` — if it returns `false`, the URL was
  already attempted and we skip it. Crucially, the URL is recorded as
  visited *before* the network call, so retries after timeout/404 don't
  inflate the count (Section 2 requirement).
- Parse with `parserFactory.get(url).parse()`.
- Merge each word into `counts` with `compute()`.
- For every link in the result, build a child `CrawlTask` and dispatch
  via `RecursiveAction.invokeAll(subtasks)` — this is what gives true
  fan-out parallelism.

After all root tasks return:

- If `counts` is empty, return a `CrawlResult` with empty word counts.
- Otherwise call `WordCounts.sort(counts, popularWordCount)` and build
  the result.

### Step 7 — `WordCounts.java` (Section 4)

The legacy implementation used a `PriorityQueue`. Replaced with:

```java
return wordCounts.entrySet().stream()
    .sorted(new WordCountComparator())
    .limit(popularWordCount)
    .collect(Collectors.toMap(
        Map.Entry::getKey,
        Map.Entry::getValue,
        (e1, e2) -> e1,
        LinkedHashMap::new));
```

`LinkedHashMap::new` preserves the sorted order; the merge function is
unreachable in practice (entries are unique) but required by the
4-arg `Collectors.toMap` overload. The existing `WordCountComparator`
is allowed by the rubric.

### Step 8 — `WebCrawlerMain.java`

Filled in the two TODOs:

- **Result** — if `config.getResultPath()` is non-empty, call
  `resultWriter.write(Path.of(resultPath))`. Otherwise wrap
  `System.out` in a `BufferedWriter(OutputStreamWriter)`,
  call `resultWriter.write(writer)`, and `flush()` (do not close
  `System.out`).
- **Profile** — same pattern with `config.getProfileOutputPath()` and
  `profiler.writeData(...)`.

---

## 4. How to Build and Run

### Prerequisites

- JDK 17 or newer (this project uses `<release>17</release>`).
  Verified with Eclipse Temurin 25.0.1.
- Apache Maven 3.9+.

### Run unit tests

```powershell
cd starter/webcrawler
mvn test
```

Expected: `Tests run: 38, Failures: 0, Errors: 0, Skipped: 0`.

### Build the executable JAR

```powershell
mvn package
```

The maven-assembly-plugin produces a self-contained
`target/udacity-webcrawler-1.0.jar` (jar-with-dependencies, ~6.3 MB).

### Run against the sample config

```powershell
java -cp target/udacity-webcrawler-1.0.jar `
     com.udacity.webcrawler.main.WebCrawlerMain `
     src/main/java/com/udacity/webcrawler/main/config/sample_config.json
```

> Note: the rubric command shows `src/main/config/sample_config.json`,
> but in this repository the file lives under
> `src/main/java/com/udacity/webcrawler/main/config/`. Either path works
> as long as the argument points at a readable JSON file.

The crawl result JSON is printed to stdout (because
`sample_config.json` has no `resultPath`), and profile data is
appended to `profileData.txt`.

---

## 5. Verification Checklist

| Rubric requirement | Where it's enforced |
|---|---|
| `mvn test` passes | `mvn test` reports 38/38 |
| Crawler runs on real pages | `java -cp …jar … sample_config.json` |
| Respects `timeoutSeconds` | `CrawlTask#compute` deadline check |
| Profiles only `@Profiled` methods | `ProfilingMethodInterceptor#invoke` |
| Returns exact value, rethrows exact exception | `try/finally` + unwrap `InvocationTargetException` |
| `Object#equals` not profiled | `method.getDeclaringClass().equals(Object.class)` short-circuit |
| Parallel execution | `ForkJoinPool` + `RecursiveAction.invokeAll` |
| Thread-safe visited set | `ConcurrentHashMap.newKeySet()` |
| URL counted once even on failure | `visitedUrls.add` runs before parse |
| JSON config parsed with try-with-resources | `Files.newBufferedReader` |
| JSON result written with try-with-resources | `Files.newBufferedWriter` |
| Streams-only sort | `WordCounts.sort` |
| DI-injected constructor | `ParallelWebCrawler` has `@Inject` |

---

## 6. Files Changed

```
starter/webcrawler/src/main/java/com/udacity/webcrawler/
├── ParallelWebCrawler.java
├── WordCounts.java
├── json/
│   ├── ConfigurationLoader.java
│   ├── CrawlResultWriter.java
│   └── CrawlerConfiguration.java        (Jackson annotations only)
├── main/WebCrawlerMain.java
└── profiler/
    ├── ProfilerImpl.java
    └── ProfilingMethodInterceptor.java
```

No tests were modified. No new public APIs were added; existing
interfaces (`Profiler`, `WebCrawler`, `PageParserFactory`) are unchanged.
