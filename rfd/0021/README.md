---
authors: hoifanrd
state: discussion
discussion: "[#31](https://github.com/zinc-sig/affairs/pull/31)"
labels: direction, infrastructure, ux
---

# [RFD] Database Questions

An instructor cannot set a question whose answer is SQL. This RFD adds
**database questions** for MySQL, PostgreSQL, SQL Server and Oracle: the
student writes SQL, presses Run during the exam, and is graded on hidden
data. A database server runs in a container of its own beside the container
that runs the question's commands. The pipeline declares that it uses the
database with a `service "database"` block that names the server's image.
The question's language names the engine, and the engine's code in core
starts and drives the server for a Run and a graded run alike. Every test
case starts from the same database. A `service "custom"` block starts any
other server beside a graded run.

The RFD's main content is the contract between a pipeline and the platform:
what the pipeline declares, how a command learns where the database is,
where data comes from, and what the platform guarantees between test cases
and between runs. It amends [RFD 0013](../0013/README.md) (the pipeline
language), [RFD 0014](../0014/README.md) (the document snapshot) and
[RFD 0015](../0015/README.md) (the runtime).

## Background

A coding question is set up in four places, and each owns one thing. The
course's image library holds the container images that code runs in; an
instructor builds one from a base image in a terminal. An activity selects
one image under Runtime. A question selects a language under Answer Options,
from a registry the core owns; today the language drives the editor and the
syntax check. The question's grading is a pipeline
([RFD 0013](../0013/README.md)), which the console's grading builder writes
from a form and which the generator assembles into the activity's config
([RFD 0014](../0014/README.md)). A student's Run executes that pipeline on a
warm executor of the sandbox pool, with no network. A graded run executes the
same pipeline in one container made for the run
([RFD 0015](../0015/README.md)). Both receive a snapshot of the examination
document, resolved when the run starts.

A pipeline is plain commands over files. There is no shell: `command` is a
program in the image and `args` are passed as written. A test is another
command, usually `diff`, that compares a produced file with an expected one.
The language has no subject matter of its own. Its one subject, the exam,
enters as a label on a general block, `document "examination"`, and every
name an expression reads is declared by a block in the same file: `locals`,
`document`, and in the formula the empty `pipeline "<name>" {}` declaration.
When the platform owns a value that a pipeline needs, the pipeline reads it
by reference, as it reads `marking.expected_file`. Only `args` is an
expression today; `env` is a literal map.

A pipeline has two levels. A stage with scenarios runs once for each of its
scenarios, and a scenario code is a test case. A stage without scenarios
runs once for the run, and every test case starts from what it left: a
`compile` stage builds the program that each test case then executes. For
files the platform keeps this promise without doing anything, because
nothing discards the workspace between test cases.

Database questions were first asked for MySQL and PostgreSQL, and then for
SQL Server and Oracle as well
([zinc-sig/ui#803](https://github.com/zinc-sig/ui/pull/803)). Three drafts
cover the parts that do not depend on a server: the two language entries
([zinc-sig/core#822](https://github.com/zinc-sig/core/pull/822)), a syntax
check for both dialects in the linter
([zinc-sig/linter#7](https://github.com/zinc-sig/linter/pull/7)), and editor
highlighting ([zinc-sig/ui#803](https://github.com/zinc-sig/ui/pull/803)).
None of them can run an answer.

The first approach started the server inside the run container with a
script ([zinc-sig/core#808](https://github.com/zinc-sig/core/issues/808)).
It works for MySQL and PostgreSQL with changes to the sandbox. It cannot
work for the other two engines. Measured with the stock images, one CPU:

| | SQL Server 2022 | Oracle Free |
|---|---|---|
| Ready after start | 12 to 15 s | 25 to 33 s |
| Tasks | about 175 threads | 52 to 58 processes |
| Lowest memory limit that started | 1000 MiB | 2000 MiB |
| Fails inside the sandbox container on | the task cap, dropped capabilities, the anonymous user | the task cap, the read-only root, the anonymous user, the seccomp profile |

A server that takes 12 to 33 seconds to start cannot be started for each
command, and neither engine survives the sandbox's restrictions. So the
server has to live outside the run container and outlive a command.

The platform already runs one service on a question's behalf, the linter. It
is the platform's to run: the image comes from deployment config, the core
supervises it, and the question holds a switch and its language. A database
differs in two ways. The student's code talks to it directly, so the
pipeline has to say which database it is and where a command finds it. And
an instructor may need to change the server itself, for example to add an
extension.

One measured fact constrains how a command can be told where its database
is. All four stock clients accept the connection in their arguments. `psql`
and `sqlcmd` also accept it from environment variables. `mysql` cannot
select a database without an argument or an option file, and `sqlplus`
cannot take credentials without an argument or a login file.

## Proposal

1. **A database container beside each run, for every engine.** It shares
   the run container's network namespace and nothing else, so the server is
   at `127.0.0.1` and a Run still has no route anywhere.
2. **The pipeline declares the service and names its image.** A
   `service "database"` block under `pipeline` says that the pipeline's
   commands use a database, and its one attribute, `image`, names the
   server's image. A run starts a database container only for a pipeline
   that declares it.
3. **The image is a Docker image name or an image of the course.**
   `postgres:17` is pulled from its registry, as a base image is for the
   image builder. The name of an image in the course's library starts that
   image, so an instructor can change the server in the builder. There is no
   list of images or versions.
4. **The question's language names the engine.** A database language's
   entry in the language registry names its engine. The examination service
   writes that engine into the question's entry of the document snapshot,
   which a Run and a graded run both receive. Nothing reads the engine from
   the image. Only a question whose language is a database may declare
   `service "database"`.
5. **An engine's behaviour is code in core.** One package per engine starts
   the server, waits until it is ready, makes the account, saves, puts back
   and resets. The sandbox and the grading runner call the same package. The
   run's result lists the platform's steps of the run, such as the server
   ready, the account, save and put back, each with its time. An image that
   is not the engine of the question's language fails at the platform's
   first step on it, and the result names the step, the image and the
   engine.
6. **The activity's image runs the commands.** It holds the client the
   commands name, as it holds `python3` for a Python question, and it may
   be the same course image the block names.
7. **The run has one server and one account.** The account starts with one
   empty database of its own. It may create further databases, and it may
   not create users, logins or roles.
8. **A command reads the connection by reference.**
   `service.database.config` has five values, `host`, `port`, `user`,
   `password` and `name`, readable in `args` and `env` and resolved once
   for the run at the parse phase. Nothing else is set for the command.
9. **Every test case starts from the same database.** A stage without
   scenarios runs once, as it does today. The platform saves the database
   after those stages and puts it back after each test case.
10. **Test cases run one after another** in a pipeline that declares a
    service, so a test case's stages share the server from its first to its
    last.
11. **Data is loaded by a stage.** A stage without scenarios loads what
    every test case shares, and a stage with scenarios loads a test case's
    own. What every run shares may be prepared in a course image by a
    first-start script, when the block names that image.
12. **A graded run has a server of its own. A Run's server, whatever its
    image, is reused only after a verified reset.**
13. **The sandbox has two kinds of executor.** Today's behaviour is the
    general kind, and the database is a second. The pool keeps executors of
    several shapes side by side.
14. **A `service "custom"` block for any other server.** It names an image,
    and optionally `env` and `command`. The platform starts the server
    beside a graded run and removes it with the run. It makes no account,
    saves and puts back nothing, and does not wait for the server. A
    question whose pipeline declares it has no Run.
15. **The console writes all of it.** A language preset writes the block,
    the commands and the connection; the instructor fills in data and test
    cases.

### Abandoned ideas

- **The server inside the run container for MySQL and PostgreSQL, and a
  service for the other two.** Two models for one feature. The in-container
  model also needs shared-memory system calls in the sandbox's seccomp
  profile and a non-root user in graded runs.
- **The activity's image as the server, always.** The image and the engine
  were then stated in two places, the activity's Runtime and the question,
  and an activity, which has one image, had one engine. Naming the server's
  image in the block puts both on the question and keeps the instructor's
  own image as a choice.
- **An `engine` attribute in the block, written by the author or added by
  the generator from the question's language.** Engine names would enter
  the pipeline grammar, and the stored config would differ from what the
  author wrote. The engine travels in the document snapshot instead.
- **The engine read from the image.** Every form was tried: the image's
  name, the engine and version its configuration records, a list of
  verified image digests, and a probe of how the image behaves. None is
  complete, and a course image can hold anything. A list of digests also
  needs upkeep.
- **A language entry that holds nothing about an engine.** It went with
  reading the engine from the image. With that set aside, the language
  names the engine.
- **An engine and a version picked from a list in deployment config.** The
  platform would then start only images its tests ran on. But a changed
  server needs an operator to add an image, and so does every new version.
- **An engine's scripts in a repository of their own.** It is a second
  release for four entries.
- **Choosing the engine in the New image dialog.** The question's language
  already says which engine, so the choice would have two homes, and the
  image is made before any question exists.
- **The block written by the generator alone.** The name that commands read
  is then declared nowhere in the text the author edits. RFD 0013 rejected
  an undeclared `pipeline.<name>` for that reason.
- **A `database` block and root name.** It puts a subject word into the
  grammar. `document "examination"` shows the alternative: a general block
  whose label is the kind.
- **The platform setting each client's own settings**, such as `PGHOST` or
  a MySQL option file, so that a bare `psql` works. The pipeline does not
  show it, it serves known clients only, and `mysql` and `sqlplus` need
  files written into the run container. The stored result would no longer
  show what ran.
- **Fixed, documented coordinates typed as literals.** The values are the
  platform's, and stored text would pin where the database is.
- **Environment variables with a `$(NAME)` rule in `args`, or the same
  variables through `sh -c`.** The first is a second substitution syntax
  beside HCL's, unchecked at save, and contradicts "each argument is passed
  as written". The second brings back the shell.
- **An instructor's script with two accounts and a reference query run at
  grading time.** The instructor writes the plumbing, and a second account
  that the student must not reach exists for no other question type. An
  expected output compared with `diff` is how every coding question is
  checked.
- **A `query` step that the core executes.** It is a new step kind in both
  runtimes and a second way to run something, where `exec` is the canonical
  primitive.
- **One database per scenario on a shared server.** An answer could then
  not create a database, which a database course asks for. Scenarios that
  ran at the same time also passed data to each other through server-wide
  objects: `##` tables and application locks on SQL Server, named locks on
  MySQL.
- **A fresh server for every test case.** On Oracle it costs 52 seconds and
  4.1 GB written per test case even from a prepared image.
- **Running the seed again for every test case.** A stage without scenarios
  means "runs once". Running it again for a database needs a rule for which
  stages run again: a list, a guess from a stage's arguments, or every
  stage. Each gives one file shape two behaviours. Putting the database
  back keeps the one meaning, and it measured as fast or faster on every
  engine.
- **A new server for every Run.** It costs 3 to 145 seconds, and an Oracle
  start writes 4.1 GB.
- **A new server for every Run on a course image only.** The verified reset
  and the check are the gate for every image, a course image included.
- **Each engine's reset inside each sandbox driver.** It would be written
  once per backend for every engine.
- **One shape in the pool at a time, as today.** A paper that mixes
  questions pays a server start on each switch.
- **Every executor of a paper as a pair.** Memory is held for questions
  that never use the server.
- **A Run for a custom server, with set up, save and reset stages that the
  instructor writes.** It is a burden, it needs knowledge of the platform's
  internals, and a wrong one lets one student reach another's data.
- **A `ready` command in `service "custom"`.** A first stage waits instead,
  and the platform never runs a command in the server's container.
- **Ports, volumes and container options in `service "custom"`.** The
  network is shared, and the limits are the platform's.

## What an instructor does

| Step | A Python question today | A database question |
|---|---|---|
| Course, Images, New image | Base image `python:3.13`; install packages in the builder | Base image `postgres:17`, which holds the client; install what the course needs in the builder |
| Activity, Runtime | Select the image | Select the image |
| Question, Answer Options | Language Python | Language PostgreSQL: the editor, the syntax check, and the engine of the server |
| Question, Grading, "Compare output" | The preset writes the pipeline | The preset writes the pipeline |
| Pipeline settings | Answer file | Answer file, and a Database line: the server's image, `postgres:17` or an image of the course; every test case starts from the same database |
| What every test case shares | A compile step | Data for every test case: an SQL script, loaded once before the first test case |
| A test case | Input: text for the program. Expected output: text | Data of its own, if any: an SQL script, loaded before the answer runs. Expected output: the result |
| The Run step | `python3 main.py` | `psql`, and a connection made of five inserted names |
| The student presses Run | Sees the program's output | Sees the query's result |

The five names come from an Insert menu, the way a score inserts a test
result today. Another program, such as `python3 check.py`, gets the same
five values wherever it wants them.

The check stage runs `diff` in the activity's image. `postgres:17` holds
it, and `mysql:8.4` does not, so an instructor who builds a MySQL image
from `mysql:8.4` installs `diff` in the builder.

What "Show its HCL" shows:

```hcl
pipeline "q5" {
  submission { file = "answer.sql" }
  service "database" {
    image = "postgres:17"
  }

  # Runs once. Every test case starts from the database this stage leaves.
  stage "schema" {
    exec {
      command    = "psql"
      args       = ["--host=${service.database.config.host}", "--port=${service.database.config.port}", "--username=${service.database.config.user}", "--dbname=${service.database.config.name}", "--quiet", "--set=ON_ERROR_STOP=1"]
      env        = { PGPASSWORD = service.database.config.password }
      stdin_path = "schema.sql"
    }
  }

  # Each test case loads its own rows, runs the answer, and compares the output.
  stage "load" {
    exec {
      command = "psql"
      args    = ["--host=${service.database.config.host}", "--port=${service.database.config.port}", "--username=${service.database.config.user}", "--dbname=${service.database.config.name}", "--quiet", "--set=ON_ERROR_STOP=1"]
      env     = { PGPASSWORD = service.database.config.password }
      scenario "sample" { stdin_path = "shop.sql" }
      scenario "case-2" { stdin_path = "examination-assets/q5/shop-2.sql" }
    }
  }

  stage "run" {
    exec {
      command    = "psql"
      args       = ["--host=${service.database.config.host}", "--port=${service.database.config.port}", "--username=${service.database.config.user}", "--dbname=${service.database.config.name}", "--quiet"]
      env        = { PGPASSWORD = service.database.config.password }
      stdin_path = "answer.sql"
      scenario "sample" { stdout_path = "sample.out" }
      scenario "case-2" { stdout_path = "case-2.out" }
    }
  }

  stage "check" {
    exec {
      command = "diff"
      scenario "sample" { args = ["sample.out", "sample.expected"] }
      scenario "case-2" { args = ["case-2.out", "examination-assets/q5/case-2.expected"] }
    }
  }
}
```

What runs, in order:

1. `schema`, once.
2. Test case `sample`: its `load`, `run` and `check`.
3. The platform puts the database back to what `schema` left.
4. Test case `case-2`: its `load`, `run` and `check`.

A question whose test cases all use the same data needs no `load` stage, and
one whose test cases share nothing needs no `schema` stage.

`shop-2.sql` and `case-2.expected` are assets hidden from Run. In a
student's Run the `load` of `case-2` fails for want of its file, and the
existing dependency gating skips that case's `run` and `check`, as it does
for any hidden test. When `schema` fails, the same gating skips every test
case.

The presets for the four clients, where `d` stands for
`service.database.config`:

| Engine | Command | Arguments | Environment |
|---|---|---|---|
| PostgreSQL | `psql` | `["--host=${d.host}", "--port=${d.port}", "--username=${d.user}", "--dbname=${d.name}", "--quiet", "--set=ON_ERROR_STOP=1"]` | `{ PGPASSWORD = d.password }` |
| MySQL | `mysql` | `["--host=${d.host}", "--port=${d.port}", "--user=${d.user}", "--skip-commands", d.name]` | `{ MYSQL_PWD = d.password }` |
| SQL Server | `sqlcmd` | `["-C", "-X", "-I", "-S", "${d.host},${d.port}", "-U", d.user, "-d", d.name, "-i", "/dev/stdin"]` | `{ SQLCMDPASSWORD = d.password }` |
| Oracle | `sqlplus` | `["-S", "-L", "-R", "3", "${d.user}/${d.password}@//${d.host}:${d.port}/${d.name}"]` | none |

Each of these forms was run from a locked-down run container against a
server in a second container, with the data and then the answer on standard
input.

- **The password.** The presets pass it through the client's own variable
  where it reads one. A result shows the command and its arguments and not
  its environment, so the password does not show on the result screen.
  `sqlplus` reads no such variable, so on Oracle the password is in the
  logon argument and shows. Results are not masked.
- **The client's own commands.** `--skip-commands`, `-X` and `-R 3` take
  the client's shell and file commands away from the script it is fed, so
  an answer cannot start a program in the run container through the client.
  `DELIMITER`, `GO` batches and scripts on standard input keep working.
  `psql` has no such switch.
- **Errors and output.** `--set=ON_ERROR_STOP=1` makes a data script with
  an error fail its stage, and `--quiet` keeps command tags out of the
  compared output. `sqlcmd` runs nothing from standard input without a
  final `GO` unless it is given `-i /dev/stdin`, and needs `-I` for
  filtered indexes and indexed views. On Oracle no flag stops at an error:
  the script starts with `whenever sqlerror exit failure`, which the
  console's template writes.

## The `service` block

### Syntax and placement

```hcl
pipeline "q5" {
  service "database" {
    image = "postgres:17"
  }
}
```

- **Placement.** Under `pipeline`, beside `submission` and `resources`,
  which also say what the run needs from the platform. A pipeline has at
  most one service block, of either kind.
- **Label.** The kind of service. Two kinds are defined: `database`, a
  server the platform runs as an engine, and `custom`, a server it has no
  code for (see [A custom service](#a-custom-service)).
- **`image`.** Required, and the `database` block's one attribute. The
  block holds no engine. The generator passes it through unchanged.
- **A Docker image name.** `postgres:17`, `mysql:8.4`,
  `mcr.microsoft.com/mssql/server:2022-latest` or
  `container-registry.oracle.com/database/free:latest`, written as for
  `docker run`. It follows the rules of a base image in the image builder:
  any registry the deployment allows, and never the platform's own registry
  by address. The backend pulls it when it first needs it and keeps it. A
  tag such as `postgres:17` moves when the vendor publishes a new build, so
  two backends may hold different builds of it; an instructor who wants one
  build writes a full version or a digest. Save checks the name, its
  registry, and that the image exists, by reading its manifest from the
  registry; it pulls nothing. A registry that cannot be reached at save
  gives a warning, and the first run that pulls the image fails at that
  step, with the image named, if it is missing.
- **An image of the course.** The name of an image in the course's library,
  which is unique in the course. A course image of the name is looked for
  before a public image, as `docker run` uses a local image before it
  pulls. The reference follows the image when it is rebuilt, as an
  activity's Runtime does. Only this course's images are reachable.
- **A database language.** The block needs a question whose language is a
  database, because the language names the engine. A question in another
  language, and a config that belongs to no examination document, have no
  engine. Save refuses the block there and names `service "custom"`. A
  write that would make a question's live language and its live grading
  disagree is refused the same way.

### The reference

A pipeline that declares `service "database"` may read
`service.database.config` in the `args` and `env` of its `exec` and
`scenario` blocks. It is an object of five strings:

| Value | Meaning |
|---|---|
| `host` | Address of the server, from the run container |
| `port` | The engine's port |
| `user` | The run's account |
| `password` | The account's password |
| `name` | The account's starting database (the service name, on Oracle, where the account is the schema) |

- **The values sit under `config`, apart from the block's own attributes.**
  The block declares `image` and nothing else. A path such as
  `service.database.host` would read as an attribute of the block, which
  has none of that name. `config` holds what the platform provides for the
  declared server, so the reference and the block's schema do not overlap.
  `service.database.image` is not readable.
- **The values are the run's.** They are the same in every stage and every
  scenario, so a stage without scenarios reads the same database as the
  test cases.
- **It is readable in `args` and `env` only.** `locals`, and the `for_each`
  and `labels` of a `dynamic` block, do not read it.
- **`env` becomes a deferred expression**, as `args` is. The merge rule
  does not change: the exec's variables first, the scenario's laid over
  them. The presets need it to pass the password through the client's own
  variable. On MySQL the client also prints a warning on every command when
  the password is in its arguments.
- **There is no ready-made connection string.** One string per client
  beside the five parts it is made of would be two ways to say one thing.
- **`service "custom"` grounds no reference.** The platform chooses none of
  a custom server's values.

### Checks at save

| Diagnostic | Cause | Fix |
|---|---|---|
| `undeclared service reference` | The pipeline reads `service` and declares no `service "database"` block | Add the block |
| `service reference outside args and env` | The pipeline declares `service "database"` and reads `service` elsewhere, such as in `locals` or in a `dynamic` block's `for_each` or `labels` | Read it in the `args` or `env` of an `exec` or `scenario` block |
| Unsupported attribute | A value other than the five, such as `service.database.config.uri`, or one read without `config`, such as `service.database.host` | Use one of the five, under `config` |
| Unsupported argument | An attribute the block does not take, such as `engine` in `service "database"` or `ports` in `service "custom"` | Remove it |
| Missing required argument | The block lacks `image` | Write it |
| `unknown image` | The name is neither an image of the course nor a Docker image name from a registry the deployment allows, or that registry has no such image | Name a course image, or an image from an allowed registry |
| `service not available for this language` | `service "database"` in a question whose language is not a database, or that has no language yet | Choose a database language, or declare `service "custom"` |
| A refusal that names `service "custom"` | `service "database"` in a config that declares no `document "examination"` block | Declare `service "custom"` |
| `Refusing to make this answer modality live`, or `this marking scheme version live` | A change of a question's language, or of its live grading, that would leave `service "database"` live on a language that is not a database | Remove the block first, then change the language |
| `duplicate service block` | A second service block in the pipeline, of either kind | Keep one |
| `dependency crosses test cases` | In a pipeline with a service block, a stage with scenarios depends on a stage with scenarios that lacks one of its codes | Give both stages the same scenarios, or depend on a stage without scenarios |
| `dependency on a stage that runs last` | In a pipeline with a service block, a stage with scenarios depends on a stage without scenarios that itself depends on a stage with scenarios | Move the stage without scenarios before the test cases |

Save resolves the image's name with the same function that the sandbox and
the grading runner call: an image of the course of that name, or else a
Docker image name from a registry the deployment allows. It does not look
at what the image holds. Whether the image is the engine of the question's
language is found when the server first starts (see
[The engines](#the-engines)).

### The parse phase

The parse phase takes one more input beside the document snapshot: a secret
from which the account's values are derived. The engine is in the snapshot:
the parse reads it from the question entry whose id is the pipeline's
label. The host and the port come from the engine's package. The parse
gives the run one account, and `service.database.config` resolves to it.
The resolved pipeline carries the kind of service, the image, the engine
and the account, so both runtimes create exactly the account that the
arguments name, and neither looks anything up again. For `service "custom"`
it carries the image, `env` and `command`, so the sandbox can refuse a Run
and the grading runner can start the server.

A pipeline that declares `service "database"` and finds no engine fails
at the parse phase, alone: its resolved pipeline carries the reason, the
grading runner fails that pipeline with it, and the paper's other pipelines
are graded. The save checks above keep this from happening through an
edit; it remains possible for a stored config older than the question's
latest change. A config that receives no secret fails at the parse phase
as a whole, as a config that declares a document and receives no snapshot
does. An activity with no examination document has no snapshot, so it has
no engine.

The account's user and database name are short identifiers of the
platform's own, so no engine's naming rule reaches the author.

### Why a block

The block follows two existing declarations.

- **The formula's `pipeline "<name>" {}`** declares what the formula reads
  as `pipeline.<name>`. RFD 0013 records the trade: the block "feels like
  boilerplate for the simple case, but the consistency and validation wins
  outweigh the one-line cost". The same holds here: a misspelt or undeclared
  name is refused at save from the one file.
- **`document "examination"`** is a general block whose label is a type,
  with one type defined.

The block is not empty syntax in the sense RFD 0013 uses for the blocks it
dropped. A `database` block has two consumers, the runtime that starts the
container and the references that read it. A `custom` block has one, the
runtime that starts its container.

Two things are new. The block grounds a name from inside `pipeline` and not
from file scope, because a database belongs to one pipeline's run and a
question's fragment allows no other top-level block. And declaring it has an
effect, which `document` and the formula's declaration do not have: it
starts a container.

## The engines

The core knows three kinds of fact about an engine, and each has one home.

- **Which engine a question uses.** A database language's entry in the
  language registry names its engine and nothing else about it. An entry
  may name only an engine that has a package, which is checked when the
  registry loads.
- **How the engine behaves.** One package per engine holds its port, its
  start command, user and settings, its start steps, and its operations:
  ready, make the run's account, save, put back, reset to clean, and the
  clean check. It also names the image that the console's preset writes.
  This is code and not config, because a start entry needs scripts and
  files, such as Oracle's parameter file and SQL Server's telemetry file,
  that a config value cannot carry. The sandbox and the grading runner call
  the same package, so a Run and a graded run treat the server alike. Each
  step runs a command in the server's container through one small
  interface, which the sandbox's drivers and the grading runner's backends
  each provide, so no step is written per backend.
- **How large a server is.** Memory, task limit, data volume size and the
  replacement numbers are deployment config under one name, read by the
  sandbox and by the pipeline extension. A custom server's sizes are there
  too.

**How the engine reaches a run.** The sandbox and the grading runner know
no languages; each is told what it needs per run. Both already receive the
document snapshot, so the examination service writes the engine of the
question's language into the question's entry there, empty for any other
language. The pipeline's text holds no engine, and the snapshot's engine is
not exposed to the pipeline's or the formula's expressions.

**The language is a declaration.** "PostgreSQL" as a question's language
says: drive this server as PostgreSQL. The platform does not check the
image against it, and there is no list of images or versions. An image that
is not that engine, or a version the engine's code cannot drive, fails at
the platform's first step on it, and the result names the step, the image
and the engine. The packages are tested on PostgreSQL 17, MySQL 8.4, SQL
Server 2022 and Oracle Database Free 23.26, and the guide says so. Another
version runs when the package's steps pass on it.

**What the image has to be.** The vendor's image, or one built on it. The
engine's package relies on the vendor's layout and adds nothing to the
image:

- the vendor's start script and the server program;
- the engine's OS user;
- the settings the start script reads, its data directory and its
  first-start folder;
- the administrator's tools: `psql` and `pg_isready`; `mysql`, `mysqladmin`
  and `mysqldump`; `sqlcmd`; `sqlplus`.

An instructor's image may break that layout. That is found when the server
starts, not at save.

Start settings that the measurements require: MySQL starts without its
binary log, because with it the account may not create functions or
triggers. PostgreSQL starts with password authentication for host
connections, because the stock image trusts loopback and the run container
reaches the server over loopback. Every engine listens on `127.0.0.1` alone.

## The database container

The database container is the image the block names, started through the
vendor's entrypoint with the engine's command, user and start settings. A
saved image's own command and user are not relied on. The run container is
the activity's image, as for any coding question. It has to hold what the
commands name: the engine's client and `diff`. When it does not, the stage
fails as a command that was not found, as a missing interpreter does today.
A course image made from the vendor's image holds the client of the
server's own version. `mysql:8.4` ships no `diff`, so a MySQL course image
needs `diff` installed in the builder; this was the one failure of the
whole-pipeline check. Once it holds `diff`, one course image may serve as
both.

- **Network.** The container joins the run container's network namespace.
  On Docker it is created in that namespace. On Kubernetes it is a second
  container of the pod; in a grading Job it is a native sidecar, which does
  not hold the Job open.
- **Posture.** Its own, not the sandbox's: the engine's user, a
  size-limited data volume, memory and task limits per engine,
  no-new-privileges, capabilities dropped as far as the engine allows, and
  the runtime's default seccomp profile. Both heavy engines fail under the
  sandbox's posture.
- **Administrator access** stays in the database container. The core uses
  it through exec. The administrator has no login from the run container:
  none over the network on PostgreSQL and MySQL, and on SQL Server and
  Oracle a password made per server start that the run container never
  gets.
- **Start steps** run once per server as the administrator, before the
  account exists. They close what the stock image leaves open: rights that
  `PUBLIC` holds, the administrator's network login, and settings that let
  one database's files be attached by another.
- **Every login over the network needs a password.** The server's image
  may be the instructor's, so the platform does not rely on the start
  settings alone:
  when a server starts it checks, from the run container's side, that a
  login without a password is refused, and fails the start otherwise.
- **In a graded run** the run container has a network, because the agent
  needs Temporal and object storage, and the database container shares it.
  The server listens on loopback only, so another run's container cannot
  reach it. The database container receives none of the agent's
  credentials.
- **Oracle** refuses to start in a namespace whose only interface is
  loopback, which is what a Docker sandbox executor has. No setting removes
  the need, so a one-shot helper with `NET_ADMIN` adds a dummy interface
  with a private address and no route.
- **SQL Server** ships for amd64 only, and its binary carries file
  capabilities. It starts with every capability dropped except
  `NET_BIND_SERVICE`.

## The run's account

Before the first stage, the core makes the account that the resolved
pipeline names and one empty database owned by it, on Oracle a schema. The
database is made from the engine's default template, so what the image
prepared for every database is in it.

The account may create databases and may not create users, logins or roles.
The rights are the same in a Run and in a graded run.

| Engine | How | What does not work |
|---|---|---|
| PostgreSQL | A role with `createdb` and without `createrole`, owning its starting database | |
| MySQL | Eighteen privileges on `*.*` with partial revokes on the system schemas and on first-start schemas, which stay readable | |
| SQL Server | `CREATE ANY DATABASE`, and a server trigger that hands each new database to a disabled login, caps their number and keeps files inside the data directory | `DROP DATABASE` of a database that exists is refused |
| Oracle | A schema account with a quota and an allowlist of create rights | Creating a database. A pluggable database needs rights that include creating users |

Inside its databases the account can make tables, views, procedures,
functions, triggers and sequences. The server cannot read a file in the
workspace, because it is another container. On SQL Server the account can
still have the server read a file on the server's own disk: it can restore
a backup file into new databases of its own and attach a file (see the
next paragraph and [Save and put back](#save-and-put-back)).

**The drop on SQL Server.** No grant on SQL Server gives create, use and
drop alone. `DROP DATABASE` needs ownership of the database or
`ALTER ANY DATABASE`. The second drops every database on the server, the
run's starting database and a course image's reference data included. Ownership
also lets the account write backup, certificate and detached database
files onto the server. On a server reused between Runs, such a file named
like a server log passed the clean check, and a later Run holds the right
to attach a file. The attach of such a leftover was not run. The refusal is
therefore kept, and it has these effects:

- A seed never needs a drop, because every test case starts from the saved
  state.
- An answer that drops a database that exists fails at that statement.
  `DROP DATABASE IF EXISTS shop; CREATE DATABASE shop;` is one, when a seed
  made `shop`. `DROP DATABASE IF EXISTS` of a database that does not exist
  passes.
- The refusal is `Msg 3701` while the database is open. A database the
  account made closes after about 0.3 s idle, and the refusal is then fatal
  error 615, which ends the answer's connection.

If courses need the drop, the account becomes the owner and a SQL Server
server is never reused between Runs, so no file can reach another student.
Each Run then uses up a server, which takes 13 to 33 s to make and about
1.5 GB. Whether the saved copy survives an owner is not measured.

**The unit is the server.** One server and one account serve the whole run,
because an answer may create a database, and a database therefore cannot be
what separates one test case from the next. What separates them is the
saved state.

## The order of a run

For a pipeline that declares `service "database"`:

1. The server is ready and the run's account exists.
2. Every stage without scenarios runs once, in dependency order.
3. The platform saves the run's databases.
4. The test cases run one after another, in the order their codes first
   appear. A test case runs its scenario of each stage in dependency order.
   After a test case the platform puts the saved databases back.
5. A stage without scenarios that depends on a stage with scenarios runs
   once after the last test case, on the saved state.

A pipeline that declares `service "custom"` runs in the same order, with
these differences:

- At step 1 the server's container has started. The platform does not wait
  for the server and makes no account; a first stage without scenarios
  waits (see [A custom service](#a-custom-service)).
- There is no save at step 3 and no put back at step 4, so each test case
  sees what the earlier ones left.
- At step 5 the stage sees what the last test case left.

A pipeline with no service keeps today's order, stage by stage, with a
stage's scenarios at the same time in a graded run.

Two shapes cannot be ordered this way, and the last two rows of "Checks at
save" refuse them in a pipeline with a service block of either kind: an
edge between two stages with scenarios that gates the whole stage, since no
test case could then finish before another starts, and a test case's stage
that waits for a stage of step 5.

Running test cases one after another also closes two measured leaks.
Scenarios at the same time passed data to each other through server-wide
objects. And commands in one run container can read each other's arguments
and environment from `/proc`; with one account for the run there is no
other credential there to read.

## Save and put back

The promise is that every test case starts from what the stages without
scenarios left. The platform keeps it by saving the run's databases once
and putting them back after each test case. Whatever a test case changed,
created or dropped is undone: rows, objects, sequence and identity
counters, databases, and a change of the account's own password. A put back
is skipped when no command ran since the last one, so the test cases a Run
skips cost nothing.

Each engine keeps the saved state by its own mechanism. Times are medians
from the end of a test case to a server ready for the next, for a seed of
about ten rows and for the same plus 100,000 rows. "Seed again" is the
abandoned alternative: reset, make the account, run the seed.

| Engine | Mechanism | Save | Put back | Seed again |
|---|---|---|---|---|
| PostgreSQL | A template copy of each database | 0.80 s | 0.63 s, 0.76 s | 1.22 s, 1.89 s |
| MySQL | `mysqldump` and reload | 1.05 s | 1.40 s, 2.40 s | 1.87 s, 2.86 s |
| SQL Server | A database snapshot of each database | 0.6 to 1.4 s | 2.07 s, 2.30 s | 2.43 s, 2.84 s |
| Oracle | Flashback of the pluggable database to a guaranteed restore point | 4.4 s | 6.01 s, 8.94 s | 5.51 s, 87.78 s |

On every engine an ordinary test case, a rough one and one that went after
the saved copy were run, and after each put back a description of the whole
state equalled the one taken at save and the original password worked
again. PostgreSQL also ran 40 ordinary cycles, all equal.

- **PostgreSQL.** A template copy does not carry a database's connection
  limit, rights, comment, settings or flags, nor the account's password and
  settings. The platform records them at save and puts them back. The
  account's sessions are ended before save and before put back.
- **MySQL.** The copy is a logical one: what `mysqldump` writes comes back,
  so creation times of triggers, routines and tables are those of the
  reload. The account is made again from its saved statement and the
  platform's own grants. A copy of the data directory was slower, 2.84 s,
  and empties MEMORY tables.
- **SQL Server.** A snapshot revert rebuilds the log file, so its size
  settings are put back, with the login's password, default database and
  language. Snapshots are chosen over a backup file, which put back in
  2.43 s and 2.44 s, because the account can restore a backup file into new
  databases of its own that skip the cap. The three test cases pass on
  snapshots in the engine's standing test, and the state comparison on
  snapshots was equal 10 of 10.
- **Oracle.** The whole pluggable database returns, so nothing is put back
  by hand. The server needs a recovery area; the image is already in
  ARCHIVELOG mode. Archived redo grows by about 18 MiB per put back, and the
  end of a Run purges it. The 87.78 s is a seed written as literal INSERT
  statements on a loaded host.

The saved copy is out of the account's reach on all four engines, and is
removed at the end of the run.

## Seeding

### For every test case

A stage without scenarios runs once, as the run's account, with an SQL
script on standard input. Every test case starts from what it left. The
script only creates; the instructor never drops or resets anything. A
script that uses `random()` or the clock runs once, so every test case sees
the same rows. When the stage fails, the existing gating skips every test
case.

### For one test case

A stage with scenarios runs inside the test case, after the database was
put back. What it loads is gone when the test case ends. A hidden test
case's data is a hidden asset, as for any coding question.

The client can bulk-load a file from the workspace. In `psql` this is
`\copy`. In `mysql` it is `LOAD DATA LOCAL`, which needs two things the
stock setup lacks. The server has to run with `local_infile` on. The stock
image has it off, and a course image can set it. The client has to be given
`--local-infile=1`, which the preset does not pass. Without the flag the
client refuses the load with `ERROR 2068`. The server cannot read
workspace files, because it is another container. A 100,000-row script
loads in about 1 s on PostgreSQL and MySQL, 12 s on SQL Server and 75 to
84 s on Oracle.

### For every run on a course image

When the block names an image of the course, the server starts from it. The
vendors' images run the scripts in their first-start folder when a server
starts on an empty data directory, and the image builder keeps files put
there. A first-start script runs as the engine's administrator before the
account exists. The pipeline shows that the server is a course image, and
which one.

| Prepared in the builder | Reaches a test case |
|---|---|
| An extension package alone (`pgvector`) | No. The account may not create it: "Must be superuser to create this extension" |
| The package, and a first-start script that creates it in `template1` | Yes, in every database made from the default template |
| A reference table made in `template1` by a first-start script | Yes, copied into the account's starting database and each database it makes |
| A server setting (PostgreSQL time zone, MySQL `local_infile`) | Yes |
| MySQL: a reference database made by a first-start script | Yes, to read. The account keeps SELECT on it and nothing else |
| SQL Server: objects a setup script puts in `model` | Yes, in every database the run makes |
| Oracle: a schema made by a startup script and granted to PUBLIC to read | Yes, to read |

Data loaded by hand in a builder session is not kept, because the vendors'
images keep their data directory in a volume, which a save does not
capture. A script or a setting that breaks the server shows at the first
run. The builder's terminal does not work on the SQL Server image, so a SQL
Server server is the vendor's image as it ships.

## Between runs

A graded run does not reuse anything. RFD 0015 rejected shared containers
for grading, and that holds: the database container is made for the job and
removed with it. A fresh server is ready in a median 2.9 s on PostgreSQL,
12.4 s on MySQL, 16.2 s on SQL Server and 145 s on Oracle from the stock
images.

A sandbox executor is warm and is reused. Its database container is reused
with it, whatever its image, under one rule: only after a verified reset.
It runs when the executor is released, after the Run's result has gone back
to the student.

1. **Reset.** End the account's sessions, then drop the account, its
   databases and the saved copy.
2. **Verify.** Compare a fingerprint of server-wide state with the one
   taken when the server was clean. It covers accounts, databases, server
   settings, open sessions, objects in shared system areas, jobs and files.
   The clean fingerprint includes whatever a course image's first-start
   scripts made.
3. **Replace on any difference.** The executor and its database container
   are destroyed and the pool makes a new pair. This uses the existing
   dirty-executor path.
4. **Replace on schedule.** A pair is also replaced after a configured
   number of jobs or age. The fingerprint cannot see an engine bug that lets
   an account reach outside its rights; the schedule is the answer to that.

| | PostgreSQL 17 | MySQL 8.4 | SQL Server 2022 Express | Oracle Free |
|---|---|---|---|---|
| Reset plus check, an ordinary job | 1.07 s | 1.71 s | 3.23 s | 9.91 s |
| Reset plus check, a hostile job | 4.68 s | 4.66 s | 5.13 s | 14.29 s |
| Clean again | 20 of 20 | 20 of 20 | 20 of 20 | 20 of 20 |
| An account planted behind the reset's back | noticed | noticed | noticed | noticed |

Oracle's figures are from start steps without the 17 added revokes; with
them one ordinary job took 10.6 s. The reset and the check were measured on
the vendors' images only. A course image is reused the same way, because
the check is the gate for every image.

The check does not run between test cases. Test cases of one run are one
student's, and what a put back must give is the same starting state, which
the saved copy gives. The boundary that needs proof is the one to the next
student's Run.

## Executors in the sandbox

A Run goes through the same steps for every question: take an executor of
the pipeline's shape from the pool, write the files, run the stages, reset,
release. A server changes three of these steps, so they sit behind one
interface with two kinds of executor.

| Step | General, which is today's behaviour | Database |
|---|---|---|
| Create | The run container | The run container, then the server beside it: started, start steps run, clean fingerprint taken |
| Around test cases | Nothing | The account before the first stage; save after the stages without scenarios; put back after each test case |
| Reset | Kill processes, wipe scratch folders, verify | The same, then the engine's reset and the clean check |

- **The drivers keep how, and the kinds hold what.** The Docker and
  Kubernetes drivers create and destroy containers, a second container in
  the executor's network namespace included, and exec in a named one.
  Today's reset is written once per driver. It moves into the general kind,
  written against the driver's exec; left where it is, every engine's reset
  would be written once per driver.
- **The general kind is a move, not a change.** A pipeline with no service
  behaves as it does today: the same reset, the same order, the same shape.
  The existing sandbox tests are the proof.
- **The pool keeps several shapes.** The server's image and the engine are
  part of an executor's shape, so a pipeline that declares
  `service "database"` gets a pair and any other pipeline of the paper a
  plain executor. Today the pool keeps one shape at a time: a Run destroys
  every idle executor of another shape and creates its own while the
  student waits. That is cheap for a plain container and costs 3 to 145 s
  for a server. Warm-up makes one executor per shape the paper's pipelines
  need, but those shapes carry no server, and a destroyed executor is
  replaced only when the next Run asks. In this design idle executors of
  other shapes stay, the longest idle one goes when the pool is full,
  warm-up makes one executor per shape the paper's pipelines declare,
  servers included, and a destroyed executor is replaced in the background.
- **Limits follow the kind.** An executor is given three minutes to be
  created and ten seconds to be reset today. One Oracle start from the
  stock image took 254 s to a server known clean, and Oracle's engine reset
  and check alone take 9.91 s median after an ordinary job and 14.29 s
  after a hostile one. So both time limits come from the executor's kind:
  the general kind keeps today's, and the database kind gives them per
  engine. The pool's size counts the server's memory, so a pair weighs more
  than a plain executor.
- **A pipeline that declares `service "custom"` gets no executor.** Its Run
  is refused, with the reason, before an executor is taken.

## A custom service

`service "database"` is the form the platform knows how to run. For a
server it has no engine code for, such as Redis, and for a pipeline with no
database language, the pipeline declares the server itself:

```hcl
pipeline "cache-lab" {
  submission { file = "answer.py" }
  service "custom" {
    image   = "redis:7.4"
    command = ["redis-server", "--save", "", "--bind", "127.0.0.1"]   # optional
    env     = { TZ = "UTC" }                   # optional
  }

  # Runs once. The platform does not wait for the server, so this stage does.
  stage "wait" {
    exec {
      command = "sh"
      args    = ["-c", "until redis-cli ping; do sleep 0.2; done"]
    }
  }

  stage "run" {
    exec {
      command = "python3"
      args    = ["answer.py"]
      scenario "sample" { stdout_path = "sample.out" }
    }
  }
}
```

The block:

- **`image`**, required: a Docker image name or an image of the course,
  resolved as for `service "database"`.
- **`env`**, optional: variables for the server's container.
- **`command`**, optional: replaces the image's command, as
  `docker run <image> <command>` does. The image's entrypoint stays.
- Nothing else. There are no ports, because the server shares the run
  container's network and a command reaches it at `127.0.0.1` on the port
  the server listens on. There are no volumes and no container options:
  the limits are the platform's (capabilities dropped, no new privileges,
  memory and task limits from deployment config), and an image that needs
  more does not start. There is no `service.custom` reference, because the
  platform chooses none of the values.

What the platform does, and does not do:

- It starts the server beside the run container of a graded run and
  removes it with the run.
- It does not wait for the server. A first stage without scenarios waits,
  from the run container, with the client the question needs anyway.
- If the server's container exits before the stages end, the run stops with
  a platform error that shows the end of the container's log.
- It makes no account, and saves and puts back nothing. Test cases run one
  after another and each sees what the earlier ones left. Cleaning up
  between them is a stage the instructor writes.
- It has no Run. A second student may get a server only after the platform
  has reset it and proved it clean, and the platform can do neither for a
  server it has no code for. A fresh custom server for every Run would be
  safe, but the pool could not warm it, and its start time is unknown. A
  question whose pipeline declares the block is graded only: the editor
  says so with the reason, and a Run request is refused with the same
  reason. Graded runs need none of this, because the server is made for the
  run and removed with it.
- The custom server's container gets one fixed posture. SQL Server and
  Oracle would not start under it, and they do not need to: they are
  engines the platform has code for.

## Security

- **What protects the database is reachability.** Only the run's own
  containers share the namespace. A Run has no route anywhere, and in a
  graded run the server listens on loopback only.
- **The server's image may be the instructor's.** It runs in the database
  container only, with that container's posture, and receives none of the
  agent's credentials. An instructor already chooses the image the commands
  run in. A public image is held to the registries the deployment allows
  for base images.
- **Every login needs a password.** The run container reaches the server
  over loopback, and the stock PostgreSQL image trusts loopback. Without a
  start setting, a command in the run container logged in as the
  administrator with no password. PostgreSQL is therefore started with
  password authentication for host connections, and the platform checks at
  every server start that a login without a password is refused.
- **The administrator never enters the run container.** It has no network
  login, or a password made per server start that only the core holds.
- **The account's password is not a secret from the student**, whose own
  SQL runs as that account. Resolved arguments are stored with every result
  and shown unless the stage hides its metadata; the environment is not.
  The presets pass the password through `env`, so it does not show. On
  Oracle it is in the arguments and shows.
- **One account, one run.** Commands in a run container can read each
  other's arguments and environment from `/proc`. Every command of a run
  uses the same account, and no process outlives its command, so there is
  no other credential to read.
- **A client's own commands** (`\!` in `psql`, `system` in `mysql`) run in
  the run container as the sandbox's user. A Python answer can already do
  the same there. The presets turn them off where the client has a switch.
- **Between test cases** the saved state is put back. **Between Runs** the
  verified reset and the scheduled replacement stand between one student
  and the next, whatever the server's image. A graded run shares nothing.
- **A custom server** has the platform's fixed posture, receives none of
  the agent's credentials, and is removed with its graded run. It never
  serves a Run, because the platform cannot reset it or prove it clean.
  The platform sets nothing about where it listens: whatever can reach the
  run container in a graded run can reach it, unless its `command` binds it
  to `127.0.0.1`, as the example does.
- **Hidden data in a graded run** is as exposed to the student's SQL as
  hidden files are to a student's program today. A restricted identity per
  command would change that for every question type and is not part of this
  RFD.

## Languages and linting

- **Language ids.** `mysql` and `postgresql` (zinc-sig/core#822), then
  `mssql` and `oracle`. There is no generic `sql` id, since it would give
  the editor and the linter no dialect. A database language's entry names
  its engine and nothing else about it: the port, the start settings and
  every step are the engine's package. The editor and the syntax check
  follow the language as for any other, the console picks its preset by
  it, and the language picker shows which languages are databases.
- **Editor.** The SQL mode with the MySQL and PostgreSQL dialects
  (zinc-sig/ui#803), then MSSQL and PL/SQL.
- **Linter.** A syntax check for MySQL and PostgreSQL (zinc-sig/linter#7).
  PostgreSQL uses the server's own parser. MySQL uses a parser with guard
  rules, and reports no false error on the statements recorded in the
  linter's test data with the real server's verdict. A check for T-SQL or
  PL/SQL is added only when a parser meets the same bar, measured the same
  way.

## Measurements

Local Docker with one CPU per server: `postgres:17`, `mysql:8.4`,
`mcr.microsoft.com/mssql/server:2022-latest` as Express, and
`container-registry.oracle.com/database/free`. The run container side had
no network, a read-only root, an anonymous user and no capabilities.

Measured:

- Start time, tasks and memory of each engine, and each sandbox restriction
  applied alone to SQL Server and Oracle.
- All four engines as a second container in the run container's namespace,
  listening on loopback only.
- The four stock clients with the connection in their arguments, and the
  flags of the presets.
- A login without a password from the run container, on all four.
- The rights of the account. One rights set passes on PostgreSQL (179 of
  179 probes) and MySQL (213 of 213), the same on a reused and a fresh
  server. The SQL Server and Oracle sets are in
  [The run's account](#the-runs-account).
- A whole pipeline by hand on each engine, with a sample and a hidden test
  case, a wrong answer, and an answer that changes data a later stage
  checks. It passed on PostgreSQL, SQL Server and Oracle. On MySQL it failed
  only because `mysql:8.4` has no `diff`.
- Save and put back on all four, against seeding again, with an ordinary, a
  rough and a saved-copy test case each. One round, not audited.
- Reset, fingerprint and a planted account on all four, 20 ordinary and 20
  hostile jobs each, on the vendors' images.
- A fresh server from the stock image and from an image with the first
  start already done.
- An image saved from the builder as the server and as the run container on
  PostgreSQL, MySQL and Oracle, first-start scripts, the template, settings
  and bulk loading. An image with no engine fails at once:
  `exec: "postgres": executable file not found in $PATH`.
- SQL Server's `tempdb` capped at 256 MB at server start.
- Scenarios at the same time on one server, and commands of two test cases
  in one run container.
- The engines' code on the four vendors' images: the three test cases on
  SQL Server snapshots, a MySQL schema set read-only kept through save and
  put back, Oracle's archived logs purged at reset, and each engine's first
  step on an image of another engine, which fails at the start step with
  the step, the image and the engine named.

Not measured:

- Kubernetes: the second container of an executor pod, and a native sidecar
  in a grading Job.
- A full recovery area on Oracle.
- A full data volume during a put back, on any engine.
- The reset and the clean check on a course image.
- What an engine's first step reports on an image of another version of
  its engine.
- A course image made from the SQL Server image without a terminal session.
  The builder's terminal exits at once on that image today.
- A public image pulled by a Kubernetes node.
- A custom service, on any image.
- A cap on temporary space on PostgreSQL, MySQL and Oracle.
- Orphan reaping in a reused run container.
- The console form.

## Changes to earlier RFDs

- **RFD 0013.** A `service` block under `pipeline`, of two kinds,
  `database` and `custom`, at most one per pipeline. A reserved
  `service.database.config` reference in the scope of `exec` and
  `scenario`, grounded by the `database` block; the `custom` block grounds
  none. `env` as a deferred expression. One more input to the parse phase,
  the secret from which the run's account is derived, and the engine read
  from the snapshot entry whose id is the pipeline's label. RFD 0013 lists
  external variable inputs as out of scope and says a pipeline is parsed
  against a fixed examination snapshot. That stays true for the author: no
  value is supplied by whoever starts a run. The added input is the
  platform's own. A pipeline that declares a service of either kind runs
  its test cases one after another, and two dependency shapes are refused
  for it at save. A pipeline whose service finds no engine fails at the
  parse phase alone, carrying the reason, and the config's other pipelines
  are still resolved. The meaning of a stage without scenarios does not
  change.
- **RFD 0014.** The document snapshot's entry for a question gains the
  engine of the question's language, which the examination service sets
  from the language registry, empty for any other language. It is not
  exposed under `document.examination` to the pipeline's or the formula's
  expressions. Saving a question's grading refuses `service "database"`
  when the question's language is not a database, and a change of either
  half that would leave the block live on such a language is refused. The generator passes the
  block through as the fragment wrote it and adds nothing to it.
- **RFD 0015.** A pipeline run may have a companion container beside the
  grading container, for a service of either kind, made and removed with
  the job. The runner backend gains an exec into it, used for
  `service "database"` only: activities wait for the server, run the start
  steps, make the account, save and put back, and each is recorded in the
  run's result with its time. No command runs in a custom companion; an
  activity watches it, and when it exits before the stages end the run
  stops with a platform error that carries the end of its log. For a
  pipeline that declares a service the workflow runs test cases one after
  another. Decision 2's one job per run and the rejection of shared
  containers for grading are unchanged.

## Open questions

1. Do the sizes of an engine (memory, tasks, data volume, replacement
   numbers) and of a custom service belong in deployment config?
2. Does the full check run at the end of a Run, off the student's path, and
   not between test cases? Test cases of one run are one student's, and a
   reset with the full check between them costs about 10 s each on Oracle.
3. Is it acceptable to have no prepared image, with the first start already
   done? The block may name any image, so there is no fixed set to prepare.
   A graded run's server then pays its full start: 2.9 s on PostgreSQL,
   12.4 s on MySQL, 16.2 s on SQL Server and 145 s on Oracle, against 1.7 s,
   2.7 s, 12.7 s and 52 s measured with one.
4. The shared temporary area keeps its growth after a reset on all four
   engines. Is a cap set at server start, with the size-limited data volume
   behind it, enough?
5. A stage without scenarios that depends on a stage with scenarios runs
   after the last test case. The proposal is that it sees the saved state,
   not what the last test case left. Is that what an instructor expects?
6. Is a course image named by its name in the course's library, and looked
   for before a public image of that name, as `docker run` uses a local
   image before it pulls?
7. A tag such as `postgres:17` moves, and two backends may hold different
   builds of it. Is recording the digest with each result enough, or should
   save pin the tag to the digest it resolved?
8. How does the student's page learn that a question has no Run? The
   proposal is a field on the question it already reads, set when the
   paper is published.
9. Where does the pool's memory budget come from when executors differ in
   size: one number per paper, or the default count times the largest
   shape? With it: once every shape has one executor, should a further
   warm-up go to the shape with the fewest ready executors, rather than the
   fewest executors, busy ones counted?
10. Are the account's values new for each run, or fixed for a given config?
    New values keep anyone from typing them as literals. Fixed values keep a
    parse reproducible. The parse derives them from a secret in the binding,
    so either is the caller's choice.
11. If T-SQL or PL/SQL gets no trustworthy parser, does the language ship
    without linting, and does the gate that holds registry languages against
    the linter's manifest change?
12. How many jobs and what age may a warm server reach before it is
    replaced?
13. A paper's pool holds five executors by default. Is that right when each
    carries a database container of 1.5 GB (SQL Server) or 2.5 GB (Oracle),
    and a paper may name several server images?
14. A Run on Oracle pays 4.4 s for the save and 6 to 9 s for each put back.
    Is that acceptable for a student's Run, or does Oracle need a limit on
    sample test cases?
15. The sandbox sets two Python variables for a Run that the pipeline does
    not write. They are the one existing case of a setting the pipeline
    does not show, and they make a Run differ from a graded run. Are they
    in scope to remove?

## Decision status

| Decision | Status |
|---|---|
| A database container beside the run container, for all four engines | decided |
| The pipeline declares `service "database"`; the block is what starts the container | decided |
| The block names the server's image and nothing else: a Docker image name, or an image of the course | decided |
| The question's language names the engine; a database language's registry entry names its engine | decided |
| The engine reaches both runtimes in the document snapshot; nothing reads it from the image, and there is no list of images or versions | decided |
| An engine's behaviour is code in core, one package per engine, called by the sandbox and the grading runner | decided |
| Only a question whose language is a database may declare `service "database"`; a question in another language and a config that belongs to no examination document use `service "custom"` | decided |
| `service "custom"` with `image`, `env` and `command`, for graded runs only: no account, no save, no put back, no ready command, no Run | decided |
| Commands read `service.database.config`: `host`, `port`, `user`, `password`, `name` | decided |
| `env` as a deferred expression | decided |
| The server is the unit: one server and one account per run | decided |
| The account may create databases, and not users, logins or roles | decided |
| A graded run has a server of its own | decided |
| Test cases run one after another in a pipeline with a service | decided |
| The two dependency shapes refused at save | decided |
| A stage without scenarios runs once; the platform saves the database and puts it back after each test case | decided |
| The save and put back mechanism: a template copy on PostgreSQL, a dump and reload on MySQL, flashback to a restore point on Oracle | decided |
| SQL Server: a database snapshot | decided; the three test cases pass on snapshots |
| The run's result lists the platform's steps with their times | decided |
| Data is loaded by a stage; shared preparation by a first-start script in a course image the block names | decided |
| Expected output compared with `diff`; no reference query | decided |
| A Run's server, whatever its image, is reused only after a verified reset; replaced on any difference | decided |
| Scheduled replacement by job count and age | decided; the numbers are open question 12 |
| Two kinds of sandbox executor: today's behaviour as the general kind, the database as a second | decided |
| The pool keeps executors of several shapes; the server's image and the engine are part of the shape; warm-up per declared shape | decided |
| Database container posture, per engine; one fixed posture for a custom server | decided |
| A native sidecar in a grading Job | decided |
| PostgreSQL started with password authentication for host connections; a login without a password checked at every server start | decided |
| MySQL started without its binary log | decided |
| The presets pass the password through `env` where the client reads one; results are not masked | decided |
| Language ids `mssql` and `oracle`; no generic `sql` | decided |
| SQL Server Express, because Developer is licensed for non-production use only | decided |
| Oracle Database Free, the edition courses already use | decided |
| SQL Server: `DROP DATABASE` of an existing database refused | decided, to revisit if courses need the drop |
| The sizes of an engine and of a custom service in deployment config | proposed (open question 1) |
| The check at the end of a Run and not between test cases | proposed (open question 2) |
| No prepared image | proposed (open question 3) |
| Temporary space capped at server start | proposed (open question 4) |
| A stage without scenarios after the test cases sees the saved state | proposed (open question 5) |
| A course image named by its name in the library, looked for before a public image | proposed (open question 6) |
| The digest of the server's image recorded with each result | proposed (open question 7) |
| The student's page learns that a question has no Run from a field set at publish | proposed (open question 8) |

## Implementation

1. **The engines** (core). One package per engine with its start steps and
   operations, registered under the engine's name in one place that the
   sandbox, the grading runner and the language registry's check read. One
   function that resolves what a block names. Tests run each engine in a
   container, on the vendor's image of each tested version and on an image
   saved from the builder. The standing test per engine seeds many kinds of
   object, saves, runs an ordinary, a rough and a saved-copy test case,
   puts back after each, and compares a description of the whole state with
   the one taken at save. The tests are heavy and get their own CI job. The
   items listed as not measured for save and put back, and for the reset on
   a course image, are checked here.
2. **The pipeline language** (core). The `service` block with its two kinds
   and its rules, `env` as an expression, the scope, the stand-in at save,
   the secret at the parse phase and the engine read from the snapshot, the
   kind, the image, the engine and the account on the resolved pipeline, the
   two dependency checks, the refusal of `service "database"` without a
   database language, the generated reference and editor schema. The
   snapshot carries the engine of the question's language, and a database
   language's registry entry keeps its engine and loses its port.
   Every process must carry the new spec before any stored config uses the
   block.
3. **The sandbox** (core). The executor kind, with today's reset moved
   into the general kind and no change in behaviour; a pool that keeps
   several shapes; and the database kind. The Docker driver pulls
   the server's image if it does not hold it, creates the database
   container from it and removes it with the executor; the Kubernetes
   driver adds the container to the pod and takes a container name for
   exec, readiness and out-of-memory attribution. The orchestrator asks the
   kind for the steps around test cases. Releasing the executor resets and
   verifies the server and marks the executor dirty on a difference. A Run
   for a pipeline with `service "custom"` is refused.
4. **Graded runs** (core). The job spec gains the companion, for either
   kind, behind a workflow version marker. Both runner backends create,
   adopt, clean up and sweep it. For `service "database"`, activities wait
   for the server, run the start steps, make the account, save and put
   back. For `service "custom"`, an activity watches the container. The
   workflow runs test cases one after another for a pipeline with a
   service. The agent and its contract do not change: the arguments are
   plain strings before they reach it. On Kubernetes the pipeline worker
   needs `pods/exec` in the grading namespace.
5. **The console** (ui). The four presets, a step for data every test case
   shares, a test-case template with optional data of its own whose
   arguments can hold a reference, the Insert menu, the Database line with
   an image field that suggests the four vendors' images and the course's
   images, and the messages in place. A question whose pipeline declares
   `service "custom"` shows no Run.
6. **SQL Server and Oracle as languages** (core, linter, ui), with the SQL
   Server image put in the course's library without a terminal session.
7. **Deployment.** Public images pulled by the backends: the registry
   allowlist, and a mirror or a pull ahead of an exam. Memory and disk for the
   database containers, the `pods/exec` rule, and the `NET_ADMIN` helper
   for Oracle.

Until step 3 ships, a database question can be written, highlighted and
linted, and has no supported way to run.

## UX

- **Instructors** set up a database question with the steps of any coding
  question. Choosing a database language and "Compare output" writes the
  block, the commands and the connection. The language picker shows which
  languages are databases. Pipeline settings show a Database line: the
  server's image, a vendor's image or one of the course's, and that every
  test case starts from the same database.
- **Data for every test case** is one step, an SQL script that runs once.
  It sits where a compile step sits for a program.
- **A test case** has a name, data of its own if any, an expected output,
  points and a sample flag. Compare gains "Ignore row order".
- **The Run step** shows the command and the connection. The five values
  are inserted names and the other arguments are literal text, as today.
  This is the one place where the form shows a reference inside arguments.
- **Mistakes** are refused at save with the diagnostics above. When a stage
  fails because the client was not found, the question editor says so in
  place and points to Runtime. When a platform step fails, the result shows
  the step, the image and the engine, and the editor points to the Database
  line.
- **The image** for a database question is made from the vendor's image,
  which holds the client. A MySQL image also needs `diff`, which
  `mysql:8.4` does not ship. The same image, changed in the terminal, can be
  named as the server. The image builder says that a saved image keeps what
  was installed and what is in the first-start folder, not a running
  server's data.
- **A custom service** has no preset; it is written as HCL. The editor says
  that the question has no Run and why.
- **Students** see no difference from other coding questions: an editor
  with SQL highlighting, a Run button, the result of their query, and lint
  messages for syntax. A question whose pipeline declares a custom service
  shows no Run button.
- **Ops** sizes the nodes for the database containers and the custom
  servers, grants the pipeline worker exec in the grading namespace, and
  decides how public images reach the backends.

## Out of scope

- **The platform's handling of a database for a question whose language is
  not a database**, such as a Python program that connects to PostgreSQL,
  and for a config that belongs to no examination document. They use
  `service "custom"`.
  An optional `engine` attribute can be added later if courses ask for
  it; no stored config changes meaning.
- **For a custom service**: a Run, a `ready` command, ports, volumes,
  container options, and more than one service in a pipeline.
- **A changed SQL Server server**, while the builder's terminal does not
  work on its image.
- **A prepared image**, with the first start already done.
- **An answer that creates users, logins or roles.**
- **An answer that creates a database on Oracle.**
- **An answer that drops a database that exists on SQL Server.**
- **The engine running beside the builder's terminal**, so an instructor
  can try a script there.
- **A restricted identity per command.**
- **An engine's code outside core**, such as a registry of scripts in a
  repository of its own.
