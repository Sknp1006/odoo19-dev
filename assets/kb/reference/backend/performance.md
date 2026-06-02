<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Performance


# Profiling


Profiling is about analysing the execution of a program and measure aggregated data. These data can
be the elapsed time for each function, the executed SQL queries...

While profiling does not improve the performance of a program by itself, it can prove very helpful
in finding performance issues and identifying which part of the program is responsible for them.

Odoo provides an integrated profiling tool that allows recording all executed queries and stack
traces during execution. It can be used to profile either a set of requests of a user session, or a
specific portion of code. Profiling results can be either inspected with the integrated `speedscope
<https://github.com/jlfwong/speedscope>`_ *open source app allowing to visualize a flamegraph*
view or analyzed with custom tools by first saving them in a JSON file or in the database.


## Enable the profiler


The profiler can either be enabled from the user interface, which is the easiest way to do so but
allows profiling only web requests, or from Python code, which allows profiling any piece of code
including tests.


**Tab: Enable from the user interface**


      #. [Enable the developer mode](developer-mode).
      #. Before starting a profiling session, the profiler must be enabled globally on the database.
         This can be done in two ways:

         - Open the [developer mode tools](developer-mode/tools), then toggle the
           **Enable profiling** button. A wizard suggests a set of expiry times for the
           profiling. Click on **ENABLE PROFILING** to enable the profiler globally.

> [Image: performance/enable_profiling_wizard.png]

```python
with Profiler():
    do_stuff()
```

> **Example:** 

```python
with Profiler(collectors=['sql', PeriodicCollector(interval=0.1)]):
    do_stuff()
```

> **Example:** 

```python
with self.profile():
    with self.assertQueryCount(__system__=1211):
        do_stuff()
```

> **Note:** The profiler is called outside of the `assertQueryCount` in order to catch queries made when exiting the context manager (e.g., flush).

> *[Auto-generated API: autoclass `Profiler()` — see Odoo source code for full documentation]*

```python
for index in range(max_index):
    with ExecutionContext(current_index=index):  # Identify each call in speedscope results.
        do_stuff()
```


## Analyse the results


To browse the profiling results, make sure that the [profiler is enabled globally on the
database](performance/profiling/enable), then open the [developer mode tools](developer-mode/tools) and click on the button in the top-right corner of the profiling
section. A list view of the `ir.profile` records grouped by profiling session opens.

> [Image: performance/profiling_web.png]

Each record has a clickable link that opens the speedscope results in a new tab.

> [Image: performance/flamegraph_example.png]

Speedscope falls out of the scope of this documentation but there are a lot of tools to try: search,
highlight of similar frames, zoom on frame, timeline, left heavy, sandwich view...

Depending on the profiling options that were activated, Odoo generates different view modes that you
can access from the top menu.

> [Image: performance/speedscope_modes.png]

- The **Combined** view shows all the SQL queries and traces merged togethers.
- The **Combined no context** view shows the same result but ignores the saved execution
  context <performance/profiling/enable>`.
- The **sql (no gap)** view shows all the SQL queries as if they were executed one after
  another, without any Python logic. This is useful for optimizing SQL only.
- The **sql (density)** view shows only all the SQL queries, leaving gap between them. This
  can be useful to spot if eiter SQL or Python code is the problem, and to identify zones in where
  many small queries could be batched.
- The **frames** view shows the results of only the [periodic collector](performance/profiling/collectors/periodic).

> **Important:** Even though the profiler has been designed to be as light as possible, it can still impact performance, especially when using the [Sync collector](performance/profiling/collectors/sync). Keep that in mind when analyzing speedscope results.


## Collectors


Whereas the profiler is about the *when* of profiling, the collectors take care of the *what*.

Each collector specializes in collecting profiling data in its own format and manner. They can be
individually enabled from the user interface through their dedicated toggle button in the
[developer mode tools](developer-mode/tools), or from Python code through their key or
class.

There are currently four collectors available in Odoo:

By default, the profiler enables the SQL and the Periodic collectors. Both when it is enabled from
the user interface or Python code.


### SQL collector


The SQL collector saves all the SQL queries made to the database in the current thread (for all
cursors), as well as the stack trace. The overhead of the collector is added to the analysed thread
for each query, which means that using it on a lot of small queries may impact execution time and
other profilers.

It is especially useful to debug query counts, or to add information to the [Periodic collector](performance/profiling/collectors/periodic) in the combined speedscope view.

> *[Auto-generated API: autoclass `SQLCollector` — see Odoo source code for full documentation]*


### Periodic collector


This collector runs in a separate thread and saves the stack trace of the analysed thread at every
interval. The interval (by default 10 ms) can be defined through the **Interval** option in
the user interface, or the `interval` parameter in Python code.

> **Warning:** If the interval is set at a very low value, profiling long requests will generate memory issues. If the interval is set at a very high value, information on short function executions will be lost.

It is one of the best way to analyse performance as it should have a very low impact on the
execution time thanks to its separate thread.

> *[Auto-generated API: autoclass `PeriodicCollector` — see Odoo source code for full documentation]*


### QWeb collector


This collector saves the Python execution time and queries of all directives. As for the [SQL
collector](performance/profiling/collectors/sql), the overhead can be important when executing a
lot of small directives. The results are different from other collectors in terms of collected data,
and can be analysed from the `ir.profile` form view using a custom widget.

It is mainly useful for optimizing views.

> *[Auto-generated API: autoclass `QwebCollector` — see Odoo source code for full documentation]*


### Sync collector


This collector saves the stack for every function's call and return and runs on the same thread,
which greatly impacts performance.

It can be useful to debug and understand complex flows, and follow their execution in the code. It
is however not recommended for performance analysis because the overhead is high.

> *[Auto-generated API: autoclass `SyncCollector` — see Odoo source code for full documentation]*


## Performance pitfalls


- Be careful with randomness. Multiple executions may lead to different results. E.g., a garbage
  collector being triggered during execution.
- Be careful with blocking calls. In some cases, external `c_call` may take some time before
  releasing the GIL, thus leading to unexpected long frames with the [Periodic collector](performance/profiling/collectors/periodic). This should be detected by the profiler and give a
  warning. It is possible to trigger the profiler manually before such calls if needed.
- Pay attention to the cache. Profiling before that the `view`/`assets`/... are in cache can lead to
  different results.
- Be aware of the profiler's overhead. The [SQL collector](performance/profiling/collectors/sql)'s overhead can be important when a lot of small queries
  are executed. Profiling is practical to spot a problem but you may want to disable the profiler in
  order to measure the real impact of a code change.
- Profiling results can be memory intensive. In some cases (e.g., profiling an install or a long
  request), it is possible that you reach memory limit, especially when rendering the speedscope
  results, which can lead to an HTTP 500 error. In this case, you may need to start the server with
  a higher memory limit: `--limit-memory-hard $((8*1024**3))`.


# Good practices


## Batch operations


When working with recordsets, it is almost always better to batch operations.

> **Example:** Don't call a method that runs SQL queries while looping over a recordset because it will do so for each record of the set. .. rst-class:: bad-example

```python
def _compute_count(self):
    for record in self:
        domain = [('related_id', '=', record.id)]
        record.count = other_model.search_count(domain)
```

   Instead, replace the `search_count` with a `_read_group` to execute one SQL query for the entire
   batch of records.

```python
def _compute_count(self):
    domain = [('related_id', 'in', self.ids)]
    counts_data = other_model._read_group(domain, ['related_id'], ['__count'])
    mapped_data = dict(counts_data)
    for record in self:
        record.count = mapped_data.get(record, 0)
```

> **Note:** This example is not optimal nor correct in all cases. It is only a substitute for a `search_count`. Another solution could be to prefetch and count the inverse `One2many` field.

> **Example:** Don't create records one after another. .. rst-class:: bad-example

```python
for name in ['foo', 'bar']:
    model.create({'name': name})
```

   Instead, accumulate the create values and call the `create` method on the batch. Doing so has
   mostly no impact and helps the framework optimize fields computation.

```python
create_values = []
for name in ['foo', 'bar']:
    create_values.append({'name': name})
records = model.create(create_values)
```

> **Example:** Fail to prefetch the fields of a recordset while browsing a single record inside a loop. .. rst-class:: bad-example

```python
for record_id in record_ids:
    model.browse(record_id)
    record.foo  # One query is executed per record.
```

   Instead, browse the entire recordset first.

```python
records = model.browse(record_ids)
for record in records:
    record.foo  # One query is executed for the entire recordset.
```

   We can verify that the records are prefetched in batch by reading the field `prefetch_ids` which
   includes each of the record ids.browsing all records together is unpractical,

   If needed, the `with_prefetch` method can be used to disable batch prefetching:

```python
for values in values_list:
    message = self.browse(values['id']).with_prefetch(self.ids)
```


## Reduce the algorithmic complexity


Algorithmic complexity is a measure of how long an algorithm would take to complete in regard to the
size `n` of the input. When the complexity is high, the execution time can grow quickly as the input
becomes larger. In some cases, the algorithmic complexity can be reduced by preparing the input's
data correctly.

> **Example:** For a given problem, let's consider a naive algorithm crafted with two nested loops for which the complexity in in O(n²). .. rst-class:: bad-example

```python
for record in self:
    for result in results:
        if results['id'] == record.id:
            record.foo = results['foo']
            break
```

   Assuming that all results have a different id, we can prepare the data to reduce the complexity.

```python
mapped_result = {result['id']: result['foo'] for result in results}
for record in self:
    record.foo = mapped_result.get(record.id)
```

> **Example:** Choosing the bad data structure to hold the input can lead to quadratic complexity. .. rst-class:: bad-example

```python
invalid_ids = self.search(domain).ids
for record in self:
    if record.id in invalid_ids:
        ...
```

   If `invalid_ids` is a list-like data structure, the complexity of the algorithm may be quadratic.

   Instead, prefer using set operations like casting `invalid_ids` to a set.

```python
invalid_ids = set(invalid_ids)
for record in self:
    if record.id in invalid_ids:
        ...
```

   Depending on the input, recordset operations can also be used.

```python
invalid_ids = self.search(domain)
for record in self - invalid_ids:
    ...
```


## Use indexes


Database indexes can help fasten search operations, be it from a search in the or through the user
interface.

```python
name = fields.Char(string="Name", index=True)
```

> **Warning:** Be careful not to index every field as indexes consume space and impact on performance when executing one of `INSERT`, `UPDATE`, and `DELETE`.