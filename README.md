# SQL Blame

**Git blame for your SQL.** An IntelliJ IDEA plugin that shows every SQL query your application executes while you
run, debug or test it, with its real parameters, its execution time and row count, and the line of your code that
executed it. Works for any JDBC stack (JPA / Hibernate, MyBatis, JdbcTemplate, jOOQ, plain JDBC), with no changes to
your project and no server.

- Copy-ready SQL: every execution with its parameters inlined and typed quoting, to paste into a database console.
- The call path of every query, with your own code in bold. One click opens the line that executed it.
- The same query with different parameters is one row with count, total and maximum time, so the expensive and the
  chatty queries stand out.
- Spring transaction, Spring Batch job and step, and the thread, when present.
- The transaction behind every query: committed or rolled back and why, who opened it with which propagation, the
  Hibernate flush that sent the statement and the entity change behind it, and every transaction of a run on a
  timeline. Rules flag unexpected rollbacks, `@Transactional` that did not apply, `LazyInitializationException` and
  other traps. Covers Spring transactions, Hibernate 5.6-7, Spring Batch 4-6, JTA with Narayana or Atomikos, CDI
  `@Transactional`, and work handed to `@Async` methods and Spring executors and schedulers
  ([docs/transactions.md](docs/transactions.md)).
- The plan of every query as a tree, a diagram or the database's own text. It is captured during the run, so it is
  still there when a Testcontainers database is gone, and Explain Analyze runs on demand
  ([docs/explain.md](docs/explain.md)).
- Run, Debug and test runs from the IDE, runs delegated to Gradle and Maven goal runs (`test`, `verify`,
  `spring-boot:run`), for applications on Java 8 or later.
- **Attach SQL Blame...** loads the agent into an application that is already running, without a restart, on your
  computer, in a container or on another machine through its debug port ([docs/attach.md](docs/attach.md)).
- Nothing leaves your machine, and parameter values can be masked.

## Requirements

- IntelliJ IDEA 2026.2 or later, including the free IntelliJ IDEA (no subscription needed).
- An application that talks to its database through JDBC, running on Java 8 or later on your machine, or elsewhere
  with a JDWP debug port you can reach.

## Getting started

1. Install SQL Blame from the JetBrains Marketplace (Settings | Plugins | Marketplace) or from a zip
   (Settings | Plugins | gear icon | Install Plugin from Disk).
2. Run, debug or test your application as usual.
3. Open the **SQL Blame** tool window (bottom). The **Queries** tab lists the queries of the run, grouped, most
   expensive first.
4. Select a query to see the SQL with its parameters, its executions and the call path. **Copy SQL** copies the
   selected execution with its parameters inlined, and **Go to Caller** (or a double-click on a frame) opens your code.
5. **Explain Plan** in the SQL toolbar of a query's detail tab shows its execution plan.

The first captured run shows a notification once, with links to turn capture off and to the settings.

In the tool window you can pick one run or all runs, filter by SQL text and minimum duration, pause recording and
clear the list. The **Processes** tab shows which JVMs have the agent attached.

For an application that is already running (started in a terminal, a local Tomcat, a container), use **Attach SQL
Blame...** in the Run menu or the tool window toolbar and pick it from the list, or enter its host and debug port on
the Remote tab. Details: [docs/attach.md](docs/attach.md).

## How it works

The plugin adds a small Java agent to the JVMs started from the IDE. The agent wraps JDBC connections inside your
application, records each statement with its parameters and the calling stack frames, and sends them over a local
socket to the IDE. It also explains the first execution of each query and sends the plan along. **Attach SQL Blame...**
loads the same agent into a running JVM, through the JDK's Attach API or a JDWP debug port. Nothing in your project
changes, with no dependency, no configuration and no build script edit.

Runs without a JDBC driver on the class path (`META-INF/services/java.sql.Driver`) do not get the agent at all, so
they pay nothing.

## Turning it off

One click on the **Capture SQL** check box in the SQL Blame tool window toolbar turns it off. While it is off, runs
start without the agent. The same switch is in Settings | Tools | SQL Blame, next to masking, the number of
executions kept and the application packages.

For a single run configuration, its SQL Blame option in the run configuration editor can be Default (follow Capture
SQL), Always or Never. While capture is off, **Run with SQL Blame** in the Run menu runs the selected configuration
once with the agent.

## Cost of the agent

The agent adds work to your application, and we would rather tell you how much than let you find out. Measured on
2026-10-25 on a laptop CPU (AMD Ryzen 7 260) with the IDE receiving every query. Your numbers depend on the machine,
the JVM and how fast your database answers.

- Each query costs about 40-50 microseconds, mostly for recording which line of your code ran it. Against a
  database in Docker (1-1.5 ms per query) that is a few percent. Against a very fast local database it is more
  noticeable.
- Each JVM start takes about 0.2-0.25 s for the agent to start, plus about 0.1-0.3 s while a Spring Boot application
  loads its classes, so roughly +0.3-0.5 s per test JVM in total. The agent keeps about 2 MiB more heap and 8-10 MiB
  more metaspace.
- A test suite against Postgres in Docker / Testcontainers runs about 7-10% longer, against a very fast local
  database about 10-20% longer. Runs that execute little SQL mostly pay the startup cost.
- A run without a JDBC driver on its class path does not get the agent. Where the plugin cannot see the class path
  in advance (runs delegated to Gradle), the agent only checks it and stops, which takes about 10-45 ms per JVM
  start.
- With capture off the agent is not attached at all, and when no IDE is listening to a run it records nothing.
- Capturing the plan of each query's first execution added 0.1-1.8% to test time on top of the agent (measured
  2026-11-01, same machine), with at most 2 000 plans and 5 s of EXPLAIN time per JVM. It can be switched off in
  Settings | Tools | SQL Blame | Explain plans.
- An agent attached to a running application costs the same per query as one started with the JVM (within 1.6%,
  3.4% when the events travel over the debug port, measured 2026-11-03). Loading it takes about 0.5 s locally and
  about 1 s remotely, and the first 10 s after that run 2-5% slower while the JVM compiles the agent's code.
- The transaction history, with everything on, added 0-3.8 percentage points to test time in short test JVMs (most
  against a fast local database), and 1.5% to a running Hibernate application, 3.0% after an attach (measured
  2026-11-18). The history, or only its Hibernate part, can be switched off in Settings | Tools | SQL Blame
  ([docs/transactions.md](docs/transactions.md#cost)).

If the IDE cannot keep up, the agent drops events instead of slowing your application down, and the Processes tab then
says how many were dropped.

## Privacy

- Everything stays on your machine. The agent sends events only to the IDE that started the run, over a socket on
  `localhost` protected by a per-session token. An application attached remotely sends them over your network to
  your IDE, protected by the same kind of token but not encrypted, and the IDE sends the agent jar to the
  application through its debug port.
- No telemetry, no analytics, no server of ours. SQL Blame makes no network calls of its own except the EXPLAIN
  statements it sends to your application's database. Licensing goes through the IDE's own JetBrains Marketplace
  licensing.
- Error reports: when SQL Blame causes an error in the IDE, the IDE's error dialog can send its stack trace to the
  plugin's page on JetBrains Marketplace. Nothing is sent unless you choose to send it there.
- **Mask parameter values** (Settings | Tools | SQL Blame) replaces every value with `***` inside your application
  for runs started afterwards, and in the tool window at once. Copied SQL then contains `'***'` instead of values.
  The transaction history then leaves out entity ids and exception messages, which may contain values too.
- Captured queries live in the IDE's memory (by default the newest 50 000 executions per project). Finished runs are
  also saved in a run history in the IDE's system directory, never in your project (at most 100 runs and 1 024 MB
  per project by default), so they survive closing the IDE. Switch it off or clear it in Settings | Tools | SQL
  Blame, Run history ([FAQ](docs/faq.md#where-is-the-run-history-kept)).
- Execution plans are kept with the run, in the history and in exported files. To explain a query again after the
  application ended, SQL Blame keeps the database login the application used (JDBC URL, user, password, driver) in
  the IDE's password storage only, never in files or logs. You can turn it off or forget the logins in
  Settings | Tools | SQL Blame | Explain plans ([FAQ](docs/faq.md#which-login-does-explain-plan-use-after-the-run)).

## Limitations

Remote JVMs without a debug port, reactive drivers (R2DBC), JDBC drivers in isolated class loaders, Gradle tasks
that run tests only as a dependency and some Maven setups are not captured. After an attach, connections the
application opened earlier and still holds are not captured either. Details and workarounds: [FAQ](docs/faq.md) and
[docs/attach.md](docs/attach.md).

The transaction history links an `@Async` method to its transaction on every executor. A task given to an executor
directly is linked only when Spring code runs around it on the worker thread, so not for `new Thread`,
`CompletableFuture`, a plain JDK executor or Spring Boot's executor on virtual threads. JTA scopes show the timeout as
their only attribute. CDI `@Transactional` was tested in Weld SE with Narayana, not in Quarkus or an application
server. The full list is in [docs/transactions.md](docs/transactions.md#what-is-not-covered).

## License and price

SQL Blame is a paid plugin with a 30-day free trial, sold through the JetBrains Marketplace. Beta builds need no
license and have no expiry date.

## Support

- Questions, bugs and ideas: [issues](https://github.com/rwdevtools/sqlblame/issues) (public, so do not post data that
  belongs to your employer or clients) or e-mail rw.devtools@gmail.com.
- Answers: within two working days for a problem that stops your work, within five working days for everything else.
- Errors in the IDE caused by SQL Blame can be sent from the IDE's error dialog. They reach the author through
  JetBrains Marketplace.
- Security problems: see [SECURITY.md](SECURITY.md).

## Legal

[End user license agreement](EULA.md) · [Privacy statement](PRIVACY.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt) ·
[Changes](CHANGELOG.md)

The source code of SQL Blame is not public. This repository holds its documentation and issue tracker.
