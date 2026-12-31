---
title: "Jensderond/ddev-otel-apm"
github_url: "https://github.com/Jensderond/ddev-otel-apm"
description: "Local APM for any DDEV PHP project: every request, SQL query, HTTP call and template as a trace, in Jaeger"
user: "Jensderond"
repo: "ddev-otel-apm"
repo_id: 1516446801
default_branch: "master"
tag_name: "v1.2.0"
ddev_version_constraint: ">= v1.24.3"
dependencies: []
type: "contrib"
created_at: "2026-12-29"
updated_at: "2026-12-30"
workflow_status: "unknown"
stars: 0
---

# ddev-otel-apm

Local APM for any DDEV PHP project: request traces, every SQL query, outgoing
HTTP call and rendered template, and the number of file lookups, viewed in [Jaeger](https://www.jaegertracing.io/). No code changes and
no `composer require`.

- **Instrumentation:** the [OpenTelemetry PHP Distro](https://github.com/open-telemetry/opentelemetry-php-distro)
  (native `.deb`, amd64 and arm64) traces incoming requests, PDO, MySQLi,
  PostgreSQL and cURL, and sends spans in the background.
- **Backend:** Jaeger v2 all-in-one with in-memory storage: no database, nothing
  on disk, empty again after `ddev restart`.
- **Templates and files:** the exact time of every Twig and Blade template, and the
  number of file checks and reads. Off by default, because measuring takes time:
  `ddev apm insights on`.
- **Switch:** `ddev apm off` removes the overhead without a rebuild.

For a window that finds what makes a page slow in these traces, see
[Flatline](https://github.com/Jensderond/flatline).

## Requirements

- DDEV v1.24.3 or newer
- PHP **8.2 to 8.6** (`php_version` in `.ddev/config.yaml`). The distro does not
  support 8.1 or older: the extension then stays unloaded and the site works as before.
- `webserver_type` `nginx-fpm` or `apache-fpm`

## Install

```bash
ddev add-on get Jensderond/ddev-otel-apm
ddev restart
ddev jaeger                                # opens https://<project>.ddev.site:16687
```

Load any page, then pick your project in the **Service** list in Jaeger and click
**Find Traces**, or run `ddev apm analyze /` for a summary.

Adding it to a project that already has its own DDEV setup (hooks, other
add-ons, a team sharing `.ddev`)? See
[docs/setup-existing-project.md](https://github.com/Jensderond/ddev-otel-apm/blob/master/docs/setup-existing-project.md), a worked
example with the checks to run first and what to commit.

## Usage

| Command | What it does |
| --- | --- |
| `ddev jaeger` | Opens the Jaeger UI |
| `ddev apm` | Shows whether tracing is on now and after a restart, whether the extension is loaded, and the Jaeger URL |
| `ddev apm off` | Stops tracing right away (php-fpm reload, no rebuild) and remembers it across restarts |
| `ddev apm on` | Turns tracing back on |
| `ddev apm insights on\|off` | Also records templates and file lookups. Right away, and remembered across restarts. See [Templates and file lookups](#templates-and-file-lookups) |
| `ddev apm functions on\|off` | Also samples which PHP functions run. Right away, and remembered across restarts. It makes pages slower. See [Which PHP code uses the time](#which-php-code-uses-the-time) |
| `ddev apm analyze [/path \| URL \| trace-id]` | Summarises one request: DB vs PHP time, N+1 candidates, repeated and slow queries, HTTP calls, errors. See below |
| `ddev apm compare BEFORE AFTER` | Shows what changed between two analyses of a page. See below |

Only web requests are traced. CLI commands (`composer`, `craft`, `artisan`,
`drush`) are left alone so they stay fast. To trace one CLI run anyway:

```bash
ddev exec php \
  -d extension=/opt/opentelemetry/php/distro/opentelemetry_php_distro_loader.so \
  -d opentelemetry_distro.bootstrap_php_part_file=/opt/opentelemetry/php/distro/php/bootstrap_php_part.php \
  craft queue/run
```

Craft's queue over the web and the timers of its control panel are left out as well: see
[Requests that are not recorded](#requests-that-are-not-recorded).

## Analyzing a request: `ddev apm analyze`

```bash
ddev apm analyze /products        # request the page now and analyze exactly that request
ddev apm analyze                  # the most recent trace
ddev apm analyze 3f2a…c9          # a trace already in Jaeger
ddev apm analyze /admin -H 'Cookie: CraftSessionId=…'   # a logged-in page
ddev apm analyze / --repeat=5     # request it 5 times, report the median run
ddev apm analyze / --json         # machine-readable, for scripts and AI agents
```

For a path or URL it sends the request itself with a `traceparent` header. The
trace ID is then known in advance, so other requests can't get mixed in. The
report (excerpt, from a small Laravel test app):

```text
GET /everything  → 200  https://my-shop.ddev.site/everything
trace 344f64fa…  https://my-shop.ddev.site:16687/trace/344f64fa…

Time    273.5 ms total: database 24.4 ms (9%), outgoing HTTP 0 ms, PHP/other 249.1 ms (91%)
Work    66 queries (6 distinct statements), 0 HTTP calls, 377 spans, 0 errors

N+1 candidates (same statement ≥10× in a row)
  1. 60× in 35.5 ms (13% of the request), 5 ms of that in the queries themselves
     select * from `authors` where `authors`.`id` = ? limit ?
     tables: authors. Find the loop that does this per item; eager-load or batch it.
  All loops together: 35.5 ms (13% of the request). Loops overlap, so the lines above do not add up.
  A fix wins back at most the loop time and at least the query time: PHP work in the loop that is not about the query stays.

PHP/other time: 228.2 ms in stretches without any query, 20.9 ms in short gaps between queries
     178.6 ms  at +48.1 ms, after: select * from `posts`
      …
```

Then come lists of the most repeated statements, the most time per statement,
the slowest single queries (to `EXPLAIN`), outgoing HTTP calls and errors.

How to read it:

- **N+1 candidates** are statements run at least 10 times (`--min-repeat`) one
  after another. The first time on each line is how long the loop ran: its
  queries and the PHP work between them. Longer pauses, where the page did
  something else, are left out. A fix wins back at most that time and at least
  the query time, because PHP work in the loop that isn't about the query
  stays. Expect a result nearer the query time when each iteration also renders
  something.
- **"The SQL of … queries is missing"** or `(statement not recorded)`: older versions of
  this add-on lost the SQL of some queries on pages with many. One loop then shows up as two,
  each with too few runs. [Update the add-on](#configuration), run `ddev restart` and load the
  page again.
- **Same loop as #n**: statements that repeat about as often over the same
  stretch belong to one loop, so one fix handles them all. Their times cover
  the same stretch, so don't add them up: **All loops together** counts each
  moment once.
- **where:** shows the filter. `id = ?` repeated is the classic N+1: one row
  per iteration, where one `IN (…)` query or eager loading would do.
- **[dev]** marks what only a dev setup does. Schema lookups
  (`information_schema`, `SHOW FULL COLUMNS`) are cached outside dev mode;
  Craft with `devMode` on runs them on every request. A failed call to
  `localhost` is a dev server that isn't running, such as the Vite ping. Those
  errors are counted apart, as `(+1 dev-only)`.
- **PHP/other time** shows where in the request the PHP time sits: the longest
  stretches without any query, each with the statement that ran just before
  it. The trace only has spans for queries and HTTP calls, so by default it
  can't say which PHP code used that time. For templates, turn on
  [insights](#templates-and-file-lookups); for other code, see
  [Which PHP code uses the time](#which-php-code-uses-the-time).
- Statements are grouped with their values replaced by `?`. The distro doesn't
  record bound parameter values. "Identical SQL every time" means the exact same
  query ran repeatedly (no parameters), so caching or hoisting it fixes it.
- The SQL tells you *what* repeats, not *where* in the code. Search the code
  for the table names, or open the trace in Jaeger (link at the top) to see
  what runs around the loop.

### Templates and file lookups

```bash
ddev apm insights on     # no restart needed
ddev apm analyze /products
```

The report then has two more sections (example):

```text
Templates: 94 renders of 6 templates, 218.8 ms. Exact time of each, without the templates it renders
      87.1 ms      1×  lab.everything
      70.4 ms      1×  lab.partials.sidebar
      39.5 ms     60×  lab.partials.post (21 ms of that in queries)
File lookups: 430 in 4.1 ms (428 checks, 1 directory lists, 1 reads) on 41 paths. Not include, require or the autoloader
       2.9 ms    250×  storage/lab/missing.txt  file_exists  mostly from lab.everything
```

Time in queries is counted like the database time at the top of the report: preparing
and fetching included. With insights off the report says `not measured`, never 0.

**What is measured**

- **Twig 3** (tested with 3.0 to 3.32, on PHP 8.2 to 8.6): every template, include,
  embed and layout, macros and blocks. A block counts for the template that
  defines it, also when a parent layout calls it.
- **Blade**: every view, include, layout and component: class based, inline,
  anonymous and dynamic. What you put in a slot counts for the view you wrote it in.
- **File checks and reads**: `file_exists`, `is_file`, `is_dir`, `is_link`,
  `is_readable`, `is_writable`, `is_executable`, `stat`, `lstat`, `realpath`, the
  `file…` functions (`filemtime`, `filesize` and so on), `scandir`, `glob`,
  `opendir`, `dir`, `fopen`, `file_get_contents`, `file`, `readfile` and
  `parse_ini_file`. Only the totals are kept, not each call.
- **The size of the answer**: the bytes of the body, before the web server compresses it, and its
  `Content-Type`. They are in the trace, not in the report.

**What is not**

- Files loaded with `include` or `require`, so also what the autoloader loads.
- `SplFileInfo`, `DirectoryIterator` and what is built on them, such as Symfony Finder.
- Writing, deleting and creating files, and streams that aren't files (`php://`, `https://`).
- Templates rendered inside a PHP Fiber, or with Twig's `stream()` and `streamBlock()`. Other
  code can run halfway through those without a hook showing it, so their time can't be
  exact. The report says how many there were. When a measured template starts such a Fiber or
  reads such a stream, everything that runs in it counts for that template: time, queries and
  file lookups. Its time is then too high, and not exact. (OpenTelemetry itself gives a PHP warning for a
  query or cURL call inside a Fiber. That comes with tracing, also with insights off.)
- Other template engines. A plain PHP view in Laravel is measured, with engine `php`.
- The size of some answers. It is left out when it isn't certain, see [Recorded data](#recorded-data).

A template's time includes its own queries and file lookups, and the first time also
loading the PHP classes it needs.

**What it costs**, on top of tracing itself:

| Page | Tracing off | Tracing on | Insights add |
|---|---|---|---|
| A Craft homepage: 646 templates, 1,499 queries, 3,186 lookups | 492 ms | 644 ms | +21 ms (+3.2%) |
| Made to be heavy: 722 templates, 1,286 queries, 2,650 lookups | 59 ms | 160 ms | +10 ms (+6.4%) |
| 62 templates, 66 queries | 8.3 ms | 16.3 ms | +0.5 ms (+2.8%) |
| 42 templates, 5 queries | 3.3 ms | 6.3 ms | +0.3 ms (+4.4%) |

Medians of 32 to 100 requests per column, alternating, on an M-series Mac that was doing other
work too. The last column is the median difference between paired requests.
[Recorded data](#recorded-data) describes what ends up in the trace.

### Which PHP code uses the time

Turn on sampling: the distro then samples the PHP call stack every 10 ms during each
request and adds a span for every function it sees running (inferred spans).

```bash
ddev apm functions on     # no restart needed, so the traces stay
ddev apm functions off
```

The PHP/other section then gets a list of those spans by self time (excerpt
from a Craft contact page):

```text
  PHP spans by self time (sampled, so only as exact as the sampling interval):
      46.3 ms      1×  HTMLPurifier_AttrCollections::performInclusions (53.3 ms with what it calls)
      41.3 ms      1×  craft\services\Images::getCanUseImagick (51.2 ms with what it calls)
       4.1 ms      1×  __TwigTemplate_3a1dc580…::doDisplay (108.6 ms with what it calls)  template: _blocks/form.twig
```

- **Self time** is the time in the function itself. "With what it calls" adds
  the functions below it that were also sampled, so a template with little
  self time and a large total spends its time in what it renders.
- **template:** compiled Twig classes are looked up in the compiled template
  files, which gives the template's name.
- It is a sample. A function shorter than the interval can be missed in one run and
  show up in the next. For another interval, set
  `--otel-php-inferred-spans-sampling-interval` with `ddev dotenv set` as under
  [Configuration](#configuration) and run `ddev restart`. Below 10 ms parts of the
  traces get lost, and 50 ms finds only a handful of functions on a 300 ms page.
- Sampling adds overhead, so turn it off again before you measure a change.

For exact numbers per function, profile the page with `ddev xhprof on`.

### Measuring a change: `--repeat` and `ddev apm compare`

One run is a noisy measurement, and the first request after a change is often
cold: caches are empty, so it is slower and runs more queries. `--repeat=N`
requests the page N times and reports the run with the median duration, with
the spread on a `Runs` line. A first run that is clearly slower or runs more
queries than the rest is marked cold and left out.

`--repeat` and `--json` go together in one call: the JSON then holds the
median run, plus a `runs` block with every run. Every report says which trace
it covers, on a `covers` line and in the JSON field of that name. A plain
`ddev apm analyze` right after a `--repeat` picks the most recent trace, which
is the last run and not the median one. To get the median run again, pass the
trace ID the report printed.

```bash
ddev apm analyze /products --repeat=5 --json > before.json
# make the change
ddev apm analyze /products --repeat=5 --json > after.json
ddev apm compare before.json after.json
```

The comparison (example):

```text
Before  https://my-shop.ddev.site/products  trace c084cf89…  (median of 5 runs, cold first run left out)
After   https://my-shop.ddev.site/products  trace d55c7f6a…  (median of 5 runs)

                             before      after   change
Duration ms                    21.4       11.3   -10.1 (-47%)
  without outgoing HTTP        21.4       11.3   -10.1 (-47%)
Database ms                     6.5        1.5   -5 (-77%)
Queries                          66          7   -59 (-89%)
N+1 candidates                    1          0   -1

Statements that run a different number of times
  60× → gone        select * from `authors` where `authors`.`id` = ? limit ?
  new → 1×          select * from `authors` where `authors`.`id` IN (?+)
```

Each side is a saved `--json` file or a trace ID that is still in Jaeger.
`ddev apm compare a.json b.json --json` gives the comparison as JSON. With
several runs on both sides it also says whether the two duration ranges
overlap, which means the time difference may be noise.

**Without outgoing HTTP** is the duration minus the time in outgoing HTTP
calls. An external API answers in a different time on every run, and that
ends up in the total; when a page makes such calls, read this line. The
overlap check then uses it as well.

### In scripts

`ddev apm analyze` leaves stdin alone, so it works inside a `while read` loop:

```bash
while read -r path; do
  ddev apm analyze "$path" --repeat=3 --json > "apm$(echo "$path" | tr / _).json"
done < paths.txt
```

Other `ddev` commands, `ddev exec` among them, read stdin and swallow the rest
of the loop's input. Give those `</dev/null`.

For AI agents: `ddev apm analyze <path> --json` gives the same report as JSON:
about 30 KB for a heavy Craft page (less with `--top=5`), against several MB
for the raw trace. SQL is shortened to 300 characters, with the filter in a
separate `where` field. `--full` keeps it whole. A Craft page trace has
thousands of spans, too many for Jaeger's MCP tools: they return 20 spans at a
time and can't count or group. In `summary`, `errors` leaves out
the dev-only ones (`dev_only_errors`), `schema_queries` counts the schema
lookups, and `queries_without_sql` those whose SQL is missing: above 0, the counts of loops are too low. Each candidate has `loop_ms` (the time on its line) and `window_ms`
(first to last run, pauses included). `templates` and `files` hold the sections with those names. Each has `measured`; when
that is `false` there is nothing else in it, and `templates`, `template_ms`, `file_lookups`
and `file_ms` in `summary` are `null`. `php_time` holds the PHP/other section:
`quiet_stretches` (each with `ms`, `at_ms`, and the `after_statement` and
`before_statement` around it), `quiet_ms` and `between_queries_ms`, and
`spans`. That list is empty unless inferred spans are on; then each entry has
`span`, `self_ms`, `total_ms`, `count` and, for Twig, `template`. Templates from
insights are not in that list. To check a fix, save the JSON before and
after with `--repeat=5` and run `ddev apm compare`.

## Finding N+1 queries in the Jaeger UI

Open a trace and look at the timeline under the root span (`GET /some/page`):

- **A staircase** is many short, nearly identical spans one after the other
  (`PDO::prepare` → `PDOStatement::execute`, repeated). That is a loop running one
  query per item: an N+1. Click a `PDO::prepare` span and check `db.query.text`
  (each `execute` span links back to its `prepare`). If the same statement
  repeats with only the bound values changing, eager-load the relation or fetch
  all items in one query.
- The **span count** in the trace header is a quick health check. A page that runs
  hundreds or thousands of `PDOStatement::execute` spans needs attention.
- **Trace Statistics** (the view menu at the top right of a trace) groups spans
  by name with count and total time, which shows how much of the request went to
  the database.
- **Compare** (select two traces in the search results) shows what changed after
  a fix.
- A single **long bar** is one slow query: copy `db.query.text` from its
  `prepare` span and run `EXPLAIN` on it.

## Configuration

Settings live in `.ddev/.env.web.otel-apm` and apply at the next `ddev restart`.
Change them with `ddev dotenv set`, for example:

```bash
ddev dotenv set .ddev/.env.web.otel-apm --otel-service-name=my-shop
ddev dotenv set .ddev/.env.web.otel-apm --otel-php-transaction-url-groups='/product/*,/blog/*'
```

All options: [distro configuration reference](https://github.com/open-telemetry/opentelemetry-php-distro/blob/main/docs/reference/configuration.md).

- **Updates:** `ddev add-on get` again, then `ddev restart`. That keeps the values in
  `.ddev/.env.web.otel-apm` and only adds what is missing.
- **Address of Jaeger:** `OTEL_EXPORTER_OTLP_ENDPOINT` is `http://otel-apm-jaeger:4318`. That name
  only exists inside the project and always means its own Jaeger, so the file can be shared,
  copied to another checkout and kept when you rename the project. An update puts it back in
  place of the names that older versions used, `jaeger` and `ddev-<project>-jaeger`, and leaves
  any other address alone.
- **Other OTLP backend:** point `OTEL_EXPORTER_OTLP_ENDPOINT` elsewhere and set
  `OTEL_EXPORTER_OTLP_HEADERS` if it needs a token.
- **Trace retention:** Jaeger keeps the last 100 traces, in memory. With pages of 3,200
  spans it then levels off at about 400 MB; 500 of them took 1.9 GB. To keep more:
  `ddev dotenv set .ddev/.env.jaeger --otel-apm-max-traces=300`, then `ddev restart`.
- **Jaeger config:** `.ddev/otel-apm/jaeger.yaml`. It also drops DDEV's
  healthcheck requests (`/phpstatus` runs every second). Delete its first line,
  `#ddev-generated`, before you edit it: updates and removal then leave it alone.
- **Versions:** `OTEL_PHP_DISTRO_VERSION` in `web-build/Dockerfile.otel-apm`, and
  `OTEL_APM_JAEGER_IMAGE` for the Jaeger image.

### Requests that are not recorded

By default the add-on leaves these out. No span is made for them at all:

| Request | Why |
|---|---|
| Craft's queue over the web: `queue/run`, `queue/retry` and `queue/retry-all`, which run the jobs too | One run can be a trace of hundreds of thousands of spans. We saw 650,000: Jaeger then held over 500 MB, and every search took 10 to 20% of a core for as long as that trace was in memory |
| What Craft's control panel asks on a timer: the progress of jobs, who else is editing, whether you are still logged in | An open tab asks every few seconds to every minute, and pushes the pages you want to see out of Jaeger's 100 traces |

They are recognised by their address, with the distro's setting `OTEL_PHP_EXCLUDED_URLS`. That works
with a control panel prefix, and with `index.php?p=…`. Craft puts `dontExtendSession=1` in the address of what
it asks on a timer; opening or saving something in the control panel is still recorded. So is a
page of your site that a job requests: that is a request, and a trace, of its own.

To see why a job is slow, record the queue too, and leave out only the timers:

```bash
ddev dotenv set .ddev/.env.web.otel-apm --otel-php-excluded-urls='dontExtendSession=1'
ddev restart
```

An empty value (`--otel-php-excluded-urls=`) records everything. An update keeps what you set. To go back to the default, delete
the line from `.ddev/.env.web.otel-apm`, and run `ddev add-on get` and `ddev restart`.

You can add addresses of your own. The value is a list of regular expressions, separated by commas and matched against
the path with its query string. A `/` in the query string is often `%2F`. Don't use a `|` or a comma
within an expression: the distro has its own use for those, and the expression then stops working. If your Craft
project has an `actionTrigger` of its own, add the address of its queue too.

`ddev apm` says when the setting is in use. `ddev apm analyze` can't find a trace of an address that is left out.

### How on/off works

`ddev apm` writes `opentelemetry_distro.enabled` (and `OTEL_SDK_DISABLED`) to
`99-otel-apm-toggle.ini` in the container and gracefully reloads php-fpm, the
way `ddev xdebug` does. php.ini settings take precedence over env vars in the
distro, so this applies immediately. Requests that are running at that moment get 10 seconds to
finish, and new ones wait for them; what takes longer than that ends in a 502. The 10 seconds
are in the web image (`process_control_timeout`), so they also hold for other reloads that let
php-fpm finish its work. It also stores `OTEL_PHP_ENABLED` in
`.ddev/.env.web.otel-apm`, which the next `ddev start` uses.

`ddev apm insights` works the same way with the distro's setting
`opentelemetry_distro.user_bootstrap_php_file`: a PHP file that the distro loads at the start
of each traced request, here `.ddev/otel-apm/insights.php`. It observes functions from the
outside with the distro's `hook()`. For the size of the answer it replaces the empty output buffer that
PHP starts a request with (`output_buffering`, 4096 in DDEV) by one of the same size that also counts, so
the site finds as many buffers as before. That takes less than 0.1 ms, also for a page of 1 MB.
With tracing off the file isn't loaded, so `ddev apm off` stops insights too.

There is room for one such file. If your project already uses that setting, `ddev apm insights on`
refuses and changes nothing, and `off` leaves your file alone. To use both, add this to
your own file: `require '/mnt/ddev_config/otel-apm/insights.php';`. Insights are then on as long
as that line is there, whatever `ddev apm` says.

### Reading the state from the host

Tools can see what is on without running a command, in `.ddev/.env.web.otel-apm`:

| State | How to tell |
|---|---|
| Tracing on | `OTEL_PHP_ENABLED="true"` |
| Sampling PHP functions | tracing is on, and `OTEL_PHP_INFERRED_SPANS_ENABLED="true"` |
| Insights on | tracing is on, and `OTEL_PHP_USER_BOOTSTRAP_PHP_FILE="/mnt/ddev_config/otel-apm/insights.php"`. Missing or empty is off |

`ddev apm` writes to this file only after the change has worked in the container, so it is
right after switching on or off and after a restart. In two cases it is ahead of the container
until the next `ddev restart`: right after installing, and after changing it by hand or with
`ddev dotenv set`. Take the file as settings, not as local state: if your team commits it,
switching shows up as a change in git. If you load insights from a bootstrap file of your own,
only the trace shows that they are on.

### Queries and their SQL

A `PDOStatement::execute` span doesn't have the SQL itself. It links to the `PDO::prepare` span
that does. OpenTelemetry forgets that link after every 512 spans, so a statement that is prepared
once and run 1,500 times lost its SQL for 1,245 of them. With PDO, Laravel and Yii or Craft it also
happened to single queries, wherever a batch ended between the prepare and the run. MySQLi keeps
the SQL on every span and never had this.

The add-on corrects this in OpenTelemetry's PDO code (`PDOTracker.php`) when it builds the web image
(`web-build/Dockerfile.otel-apm`). If you took that file over by deleting its first line, an update
leaves it alone: copy the part about `PDOTracker.php` from the add-on yourself.

Don't turn on `OTEL_PHP_INSTRUMENTATION_PDO_DISTRIBUTE_STATEMENT_TO_LINKED_SPANS` instead. It
puts the SQL on every span, and a page with many long queries then loses spans: the distro has a
queue of 400 KB between PHP and the process that sends them, and drops what doesn't fit.

| 1,500 and 5,000 queries, SQL as a CMS makes it | Time per page | Trace of 1,500 | Jaeger, 100 traces | Spans that arrive |
|---|---|---|---|---|
| Without the fix | 116 and 365 ms | 3.0 MB | 524 MB | all |
| With the fix | 116 and 361 ms | 3.0 MB | 527 MB | all |
| With that setting | 115 and 361 ms | 4.6 MB | not measured | 24% to 100% |
| With that setting, in batches of 128 | 117 and 365 ms | 4.6 MB | 790 MB | all |

Medians of 60 and 40 requests, alternating, on an M-series Mac that was doing other work too. The
same setup measured twice also differed by 1 to 2%, so the times are the same. Several heavy pages at the
same moment can still fill that queue, with or without the fix: a batch of 512 spans is then
missing. Analyze such pages one at a time.

## Recorded data

With insights on, a trace also holds the following. Names and meaning are stable: other tools
read them.

**One span per rendered template.** Name: `twig <template>` or `blade <view>`. Instrumentation
scope: `ddev-otel-apm.insights`. Kind: internal. Its parent is the span of the template that
rendered it. Queries and HTTP calls that a template makes are below its span, not always
directly: Laravel adds spans of its own in between.

| Attribute | Type | Meaning |
|---|---|---|
| `template.name` | string | `_partials/card.twig`, `components.alert`. Text rendered as a template is `(string template)`; an inline component is `components.<name>` |
| `template.engine` | string | `twig`, `blade`, or `php` for a plain PHP view in Laravel |
| `template.kind` | string | `render`; `embed` (named after the template it is in); `macro`; `block`, for a block of a template that isn't being rendered itself |
| `template.self_ms` | double | time in this template, without the templates it renders |
| `template.calls` | int | only on a shared span: the number of calls it stands for |
| `file.count`, `file.ms` | int, double | its file lookups. Missing when there were none |

**Totals, on the root span of the request** (the one from the distro, that has `insights.parts`):

| Attribute | Type | Meaning |
|---|---|---|
| `insights.parts` | string | what was measured: `templates,files` |
| `insights.overhead_ms` | double | time spent in the template hooks. The real cost is about twice this |
| `http.response.body.size` | int | bytes of the answer's body, before compression. Missing when it isn't certain |
| `http.response.header.content-type` | list of strings | one: what those bytes are. Only there with the size |
| `template.count` | int | renders and embeds, without macros and blocks |
| `template.total_ms` | double | time in all templates together. Use this, not the sum of the rows in `template.summary` |
| `template.unmeasured` | int | renders in a Fiber or below `stream()`. They have no span or row and aren't in `template.count`. Their time and file lookups are in those of the measured template that started them, so also in `template.total_ms`; without such a template their time is nowhere. `file.count` and `file.ms` always include their lookups |
| `template.spans_dropped` | int | templates without a span, because of the limit below |
| `template.summary` | string, JSON | list, most `self_ms` first: `name`, `path`, `engine`, `kind`, `count`, `self_ms`, `files`, `files_ms` |
| `template.summary_total` | int | rows before the limits |
| `file.count`, `file.ms` | int, double | all file lookups |
| `file.check_count`, `file.list_count`, `file.read_count` | int | the same, by kind: checks, directory lists (`scandir`, `glob`, `opendir`, `dir`), reads |
| `file.path_count` | int | distinct paths, counted up to 20,000 |
| `file.functions` | string, JSON | object: function name to number of calls |
| `file.top_paths` | string, JSON | list, most `count` first: `path`, `count`, `ms`, `functions` (object), and `template`, the one that looked it up most, missing outside templates |

```json
[{"name": "components.badge", "path": "app/View/Components/Badge.php", "engine": "blade", "kind": "render", "count": 3, "self_ms": 18.571, "files": 6, "files_ms": 0.035}]
[{"path": "storage/lab/f1.txt", "count": 70, "ms": 0.031, "functions": {"filemtime": 30, "file_exists": 20, "is_file": 20}}]
```

Paths are relative to the project, or absolute outside it. Times are in milliseconds, with
three decimals.

**Limits.** `template.count`, `template.total_ms`, `file.count`, `file.ms` and the counts by kind and function
don't depend on any limit. Neither do the numbers within a row.

| What | Limit |
|---|---|
| Spans per template | 25, after that one shared span per parent, with `template.calls` |
| Template spans per request | 2,000. Queries of a template without a span end up below the one around it |
| Rows in `template.summary` | 100 |
| Rows in `file.top_paths` | 50 |
| Each JSON attribute | 32 KB; rows are left out from the end |
| Names and paths | 200 characters |
| Distinct paths that are remembered | 20,000, in the order of first use. Later ones only count in the totals |

**Rules for reading it**

- **Not measured is not 0.** No `insights.parts` on the root span means that nothing was
  measured, and a part that isn't listed in it wasn't either. `file.count` 0 is a real 0.
  With `template.unmeasured` above 0, templates are missing, and one that started them has a
  `self_ms` that is too high.
- **No `http.response.body.size` means not known**, also with insights on. It is there for what Craft,
  Laravel and plain PHP send in the usual ways, files included. It is missing for `HEAD`, 204 and 304,
  for a page that compresses its own answer, and for a file that the web server sends
  (`X-Accel-Redirect`, `X-Sendfile`). When a page removes PHP's output buffer, or `output_buffering` is off,
  it is only there if the page sets `Content-Length`. Craft's error pages remove that buffer.
- **Use `template.self_ms`** for the time of a template, not the length of its span, or that
  minus its children. A layout's span encloses the blocks of the page, but their time belongs
  to the page. A shared span runs from the first call to the last.
- **Use the totals on the root span** for how often a template rendered or a path was looked up.
- `self_ms` includes the template's own queries, HTTP calls and file lookups. Self times never
  overlap, so they add up to all time spent in templates.
- When a page calls another traced site (or itself), the spans of that request are in the same
  trace, with their own totals on their own span. Use those of the root span.
- Jaeger 2.23 sometimes answers HTTP 500 when you ask for a trace while its spans are coming in.
  Ask again a moment later. A trace is complete when its number of spans stops changing.
- A Laravel trace has two top-level `GET` spans: the distro's, which starts first and is the
  root, and Laravel's own.

## Uninstall

```bash
ddev add-on remove otel-apm
ddev restart
```

This removes the Jaeger service, the Dockerfile snippet, both commands,
`.ddev/otel-apm` and `.ddev/.env.web.otel-apm`. The next restart rebuilds the web image
without the extension. If you made a `.ddev/.env.jaeger`, or took over a file by removing
its `#ddev-generated` line, delete that yourself.

## Tests

```bash
tests/run.sh          # the hooks on PHP 8.2 to 8.6, and the analyzer: about half a minute
tests/run.sh --ddev   # also install, switch, update and remove in throwaway DDEV projects
```

They need Docker, and use only generated data. The first run builds an image with several
versions of Twig. Independent parts run at the same time.

## Notes

- The `.deb` is unpacked with `dpkg-deb -x` and enabled for PHP 8.2 to 8.6
  in fpm/apache2 `conf.d`, and its checksum is verified. The package's own
  install script would configure only the default `php`.
- Don't run another APM agent (New Relic, Datadog, Blackfire probe) at the same
  time. Xdebug works but distorts timings.
- Jaeger's query API is at `/api/v3/...` (for example
  `ddev exec curl -s http://otel-apm-jaeger:16686/api/v3/services`). Jaeger v2.23
  removed the old `/api/services` path. An MCP endpoint for AI agents is at
  `/api/ai/mcp/`.

## License

[MIT](https://github.com/Jensderond/ddev-otel-apm/blob/master/LICENSE)
