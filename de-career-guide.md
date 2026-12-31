# The Data Engineering Guide

A beginner's data engineering guide covering why every tool exists, what it is, how it's actually used, and how to know you are ready to move on.

## How to use this guide

Imagine you could sit down with someone who has done this job for years and ask them, “Where do I start, and why?” This guide is meant to be that conversation, for the many people who don’t have that someone.

The aim of this guide is not to teach you SQL, Python or Airflow. Excellent courses, books and documentation already do that. What those resources rarely give you is the bigger picture: why each tool exists, what problem it solves, how working engineers actually use it, and how to tell when you have learned enough to move on. That is what this guide is meant to give you.

A few suggestions for reading it:
* **Read Parts 1 to 4 first, in order:** They are about the **why**, and everything later depends on them.
* **After that, dip into the tools as you need them:** Each tool chapter follows the same patern:
    * Why it exists
    * What it is
    * How engineers use it and 
    * How you will know you have got it.
* **Write things down:** There will be questions along the way. Answer them on paper, not in your head.
* **Come back:** A chapter that felt abstract at the start will make much more sense after you have built something.

There are no timelines in this guide because your life, your time and your starting point are different from everyone else’s. So go at your own pace, and keep going.

## Start Here

<details>
<summary><strong>Part 1: Why data engineering exists</strong></summary>

Let us start with a problem, and not a tool.

Imagine you work at a company that sells things online. Every time a customer browses, buys, returns or complains, data is created. The data sits in the website’s database, the payment provider system, the email tool, the support system and a dozen spreadsheets. Can you already see some of the problems? The data is scattered across several disconnected systems, and may contain mistakes.

You work as a data engineer in the data team and someone in the business has asked your team a simple question: “How much did we really earn from customers who came through last month’s campaign?” To answer this question, you would need to pull data from five places, match the same customer across all of them, fix the mistakes, and may need do all of it again next month. 

You may try to do this by hand, but it will be slow, error-prone, and would break the moment anything changes upstream.

**Data engineering exists to solve this**. Data engineers build the systems that collect data from where it’s created, move it, clean it, organise it and deliver it to the people and programs that need it, reliably and repeatedly, without someone doing it manually.

It will help you to see some of the consumers who depends on that work:
* **Data Analysts** need trustworthy tables to answer business questions.
* **Data Scientists** need clean, well-organised data before they can build any model.
* **Business teams** need dashboards that are correct and up to date.
* **Applications** sometimes need data fed back into them, such as for recommendations or fraud checks.

</details>

<details>
<summary><strong>Part 2: Why do you want to do this?</strong></summary>

Before you open a single tutorial, I want you to answer a question honestly: why do you want to be a data engineer?

I ask because this path is long, and there will be days when your pipeline fails for a reason you can’t find, when a tool’s documentation makes no sense, or when you wonder if data engineering is for you. On those days, “it pays well” or “everyone’s doing it” won't be enough reason to keep going. A clear purpose is what gets you through.

There’s no wrong answer to this queation, but some answers are better informed than others.

It’s worth knowing the less glamorous side too. Data engineers spend a lot of time on things that rarely make it into course descriptions:
* Investigating why a pipeline failed overnight
* Dealing with messy, inconsistent, incomplete data
* Talking with people to work out what they actually need
* Documenting, testing and maintaining work that already exists

There is the satisfying parts where you build systems that other people rely on, and when they work, they work quietly and everyone benefits but be mindfull that there is the less glamorous parts too.

### Write this down

Take some time and answer these for yourself:
1.  What made me interested in data engineering in the first place?
2.  What do I want my working life to look like in a few years?
3.  Which kinds of work do I enjoy, and which wear me out?
4.  Who do I want to help with my work, and how?
5.  What will I do when this gets hard?

Keep your answers somewhere you can find them. When motivation dips, they are what you will read first.

</details>

<details>
<summary><strong>Part 3: How to learn any technology</strong></summary>

Before we meet the tools, let me share the method I would use for every one of them. It works whether you are learning SQL or Kafka.

### Ask the three questions first
For any tool, before you touch it, find an answer to each of these:

1.  Why does it exist? What problem was painful enough that someone built this?
2.  What is it? What are its main parts, in plain words?
3.  How is it used? What does a working engineer do with it on an ordinary day?

This guide answers these for you, but when you meet a tool that is not here, ask them yourself.

### Learn the order for a reason
The order in this guide is not arbitrary. Each part builds on the last: you need to work with data (SQL and Python) before you can transform it (modelling and dbt), transform it before you can automate it (Docker, CI/CD, Airflow), and automate it before scale makes sense (cloud, Spark, Kafka). Skipping steps is possible, but you will often find yourself returning to fill the gap.

### Then learn by building

The fastest way to forget something is to watch someone else do it. The surest way to remember it is to use it on a problem you care about. So:
* Follow one good resource, such as the official documentation or one well-regarded course, to the end before starting another. Jumping between five tutorials may feel productive but teaches little.
* Pick a small project that needs the tool. Make it about something you find interesting.
* Type everything yourself. Copying and pasting skips the part where learning happens.
* Break things on purpose, then fix them. That’s where you learn how the tool really behaves.

### Know when you are done
Beginners often don’t know when to move on, so they either rush ahead or never leave. Each tool chapter in this guide ends with “You’re ready to move on when...”, a short list of things you can do rather than topics you have read about. If you can do them without step-by-step help, move on. You will return to the tool many times anyway.

### Useful tips

*  **Explain it out loud.** If you can’t explain a concept simply, you don’t understand it yet.
* **Put your work where others can see it.** GitHub repositories, short write-ups and community posts all invite feedback.
* **Ask good questions.** Say what you’re trying to do, what you expected, what happened, the exact error, and what you have tried.
* **Find a few peers.** Learning alongside two or three others keeps you going and shows you other approaches.

There are more tips but this should do for now, else this guide will turn into a tips database 😀.

</details>

<details>
<summary><strong>Part 4: The Big picture</strong></summary>

Before we look at tools one by one, it is useful to see the whole journey in a single picture. Data is created somewhere, collected, moved in, stored, shaped and finally put to use. You can reference this map as you learn: whenever you meet a new tool, ask which stage it serves.

![iamge](image/de-big-picture.png)

Read it from left to right. The stages are the data engineering lifecycle, and each tool in this guide mostly serves one of them. What runs underneath every stage in the diagram keeps the whole journey running reliably. This is by no means exhaustive, but enough to get you started and keep you going.

</details>

</details>

## Part 5: The Foundations

These four tools show up in almost every data engineering job, whatever else the stack contains. They are not glamorous, but everything else rests on them.

<details>
<summary><strong>Linux</strong></summary>

#### Why it exists

Nearly everything a data engineer builds ends up running on Linux. Servers, cloud machines and containers are mostly Linux, and tools like Docker, Airflow and Spark are built to run on it. Even if your laptop runs Windows or macOS, your pipelines will probably live somewhere else, on a machine with no mouse and no windows. If you don't understand Linux, every problem on those machines will feel like guesswork.

#### What it is

Simply put, Linux is an operating system. An operating system is the layer that sits between your programs and the computer hardware. Learning Linux means learning what that layer does for you:

* **Files and permissions.** How the file system is organised, who owns each file, and who is allowed to read, change or run it.
* **Processes.** What a running program is, how to see what's running, and how to stop something that has gone wrong.
* **Memory and disk.** How a machine runs out of either, and how that shows up in practice, usually as a job that mysteriously dies.
* **Users and access.** How multiple people and programs share a machine safely.
* **Packages and environment.** How software is installed, and how settings such as environment variables shape how it behaves.
* **Networking basics.** What a port is, how machines find each other, and how to check whether one can reach another.
* **Services and logs.** How programs run in the background, and where to look when they fail.
* **The command line and shell scripting.** The text interface you use to do all of the above, and how to turn repeated commands into a small script.

#### How engineers use it

Engineers use it constantly, and sometimes when something is already broken. For example, A pipeline fails overnight, and you connect to a Linux machine to read the logs. A job runs out of disk space, so you find what filled it. A script works on your laptop and fails on the server because of a permissions problem or a missing environment variable. A container won't start, and you need to understand the system underneath it to see why. Engineers who understand Linux can find and fix these problems quickly, and engineers who don't, struggles.

For engineers, understannding Linux is like understanding English. Very important.

#### You are ready to move on when you can:

* Explain the fundamental concepts
* Move around the file system, and create, copy, move and delete files from the command line
* Explain absolute versus relative paths, and what a file's permissions mean
* Check which processes are running, see how much memory and disk is free, and stop a process
* Read a log file and search it for an error
* Install a package and set an environment variable
* Explain in plain words what the kernel, a process and a user each are
* Check whether one machine can reach another on a given port
* Write a shell script that automates something you would otherwise do manually

A good way to practise is to run Linux for real, using a virtual machine, a spare computer, or a cloud machine you create for the purpose. Reading about it is not enough. You need to break things and fix them a few times.

</details>

<details>
<summary><strong>Git</strong></summary>

#### Why it exists.

Once more than one person (or more than one version of you) changes the same files, you need a record of what changed, when and why, and a way to avoid overwriting each other's work. Without it, you end up with folders named "final", "final_v2" and "final_really_final".

Git exists to solve the chaos of collaboration and the fear of breaking things. It gives engineering teams a reliable "time machine" for their code and a safe sandbox where multiple people can build features at the same time without overwriting each other's work.

#### What it is

Git is a version-control system that records the history of your files. GitHub is a website where Git repositories are stored and shared, and where teams review each other's changes.

* Git is the tool running on your computer that tracks the snapshots.
* GitHub / GitLab / Bitbucket are the cloud websites where teams host a shared copy of that Git project so everyone can collaborate.

#### How engineers use it

In data engineering, you are not just writing ad-hoc queries; you are building production systems (often in SQL, Python, dbt, or Terraform) that need to be tested and automated. Your code, configuration and documentation all live in Git. Here is what a typical day-to-day Git workflow looks like:

1. **Cloning & Branching:** You never edit the live production code directly. You pull down the latest code (`git pull`) and create a separate, safe workspace called a branch (`git checkout -b fix-null-customer-ids`).

2. **Saving Work (Staging & Committing):** As you fix the bug or write a new data model, you save snapshots of your progress with clear messages (`git add <file(s) name>` followed by `git commit -m "Filter out null customer IDs in staging table"`).

3. **Syncing & Collaborating (Pushing & PRs):** You upload your branch to the cloud (`git push`) and open a Pull Request (PR) (sometimes called a Merge Request). This lets teammates review your SQL/Python logic line-by-line before it touches the real data warehouse.

4. **Automating (CI/CD):** The moment you open a PR or merge your code, platforms like GitHub Actions automatically run tests on your code and deploy your changes to production. Don't worry about this for now, you will pick it up later.

#### You are ready to move on when you can:

* Create a repository, make changes, stage them, commit them, and push them to GitHub/GitLab.
* Work on a branch and merge it back through a pull request
* Open a Pull Request, leave a helpful review comment, and merge a PR.
* Resolve a basic merge conflict (when two people edit the same line of a file and Git asks you which version to keep).
* Use `.gitignore` properly so you never accidentally push sensitive files (like API keys, database passwords, or huge `.csv` data dumps) to a public repository.
* Undo a local mistake (e.g., discarding uncommitted changes or reverting a bad commit) without deleting the folder and re-cloning it from scratch.
* Write a README that lets a stranger understand and run your project

</details>

<details>
<summary><strong>SQL</strong></summary>

#### Why it exists

Data in a database is only valuable if you can ask it questions. SQL was designed as a common language for doing this, so you don’t have to write custom code for every question.

#### What it is

SQL (Structured Query Language) is how you define, change, query and control data in relational databases and data warehouses. You will hear it split into DDL (defining structures), DML (manipulating data) and DCL (controlling access).

#### How engineers use it

SQL is probably the most-used skill in the whole job. You will use it to explore new data, check whether a pipeline loaded correctly, clean and reshape data, and write the transformations that turn raw tables into trusted ones. The same core language works across relational databases and data warehouses (like Postgres, Snowflake, BigQuery, or Databricks), and tools like dbt, which is why it pays to learn it well.

#### You are ready to move on when you can:
* Write queries using filters, sorting, grouping and aggregates from memory
* Join several tables and explain what each join does to the row count
* Use subqueries and CTEs to break a hard question into readable steps
* Use window functions, for example ranking within groups or running totals
* Handle messy values cleanly using `CASE WHEN` and `COALESCE()`.
* Understand the difference between UNION and UNION ALL
* Create tables and views, and read an entity-relationship diagram

</details>

<details>
<summary><strong>Python</strong></summary>

#### Why it exists

SQL is brilliant at asking questions of data that’s already in a database. But much of the work happens before that: calling APIs, reading files, scraping pages, handling errors, and gluing systems together. 

For this, you need a general-purpose programming language. Python lets engineers extract messy data from the outside world, automate repetitive workflows, and integrate every other tool in the modern data stack.

#### What it is

Python is a general-purpose, high-level programming language popular for its readability and a massive ecosystem of libraries.

For data engineering, you will lean on specific concepts (like control flow, functions, data structures, errors, etc), its libraries for files, APIs and databases, and pandas for working with tabular data.

#### How engineers use it

Python is used to pull data from APIs, read and write files, load data into databases, and forms the building blocks of orchestration tools like Airflow. It is also the language Spark’s most popular interface uses.

Beginners sometimes worry they need to become software engineers building web apps or memorizing algorithms. But in reality, day-to-day data engineering Python is mostly **I/O, data contracts, and automation**:

1. **Ingestion Connectors (EL):** Fetching data from REST APIs, SFTP servers, webhooks, or SaaS tools, handling pagination and retries, and landing raw files (often JSON or Parquet) into object storage.

2. **File & Format Wrangling:** Converting between CSV, JSON, Parquet, and Avro; inspecting schemas; and streaming large files in chunks so you do not blow up memory.

3. **Data Validation & Contracts:** Checking types, required fields, ranges, and nullability at the boundary before bad payloads poison downstream tables.

4. **Orchestration & Glue Code:** Writing task definitions, custom operators, or thin CLI scripts that tie SQL models, warehouse loads, and alerts together.

5. **Lightweight Transformations & Tests:** Using DataFrame libraries (like Polars or Pandas) for small-to-medium datasets or local unit tests—while pushing heavy set-based joins/aggregations back down to SQL or a distributed engine when scale demands it.

#### You are ready to move on when you can:

* Write functions and handle errors without copying from a tutorial
* Read a CSV, JSON or Parquet file, transform it with pandas, and write it elsewhere
* Call an API and store the response in a database
* Organise code into modules and explain why you did
* Reads configuration and secrets from environment variables
* Manages an isolated virtual environment and dependencies
* Handles exceptions, timeouts, and retries gracefully
* Explain and write Object-oriented programming
* Read someone else’s Python script and describe what it does

</details>

## Part 6: Transforming Data

Getting data into a database is only half the work. The other half is making it usable, which is about design.

<details>
<summary><strong>Data modelling</strong></summary>

#### Why it exists

Imagine dumping every table from every system into one place and handing it to analysts. They would each write their own version of “revenue,” get different answers, and argue about whose number is right. Data modelling exists so that data is organised around how the business thinks, and so there’s one agreed answer.

It separates raw intake from business-ready tables so queries stay fast, costs stay predictable, and everyone agrees on what a metric actually means.

#### What it is

Data modelling is deciding how data should be structured: which tables exist, what each row represents, and how tables relate. A common approach is dimensional modelling, which splits data into fact tables (events and measurements, such as orders) and dimension tables (descriptions, such as customers or products). You’ll also meet slowly changing dimensions, which are ways of handling things that change over time, such as a customer’s address, without losing history.

#### How engineers use it

In modern data teams, data modeling is usually collaborative. Before writing transformations, engineers sketch what the final tables should look like. They ask what the business needs to measure, at what level of detail, and from which angles. Good models make queries simple and numbers consistent. Poor models make everyone’s life harder, for years.

#### You are ready to move on when you can:

* Explain the difference between a fact table and a dimension table, using an example you created
* Choose the grain of a fact table (what exactly one row means)
* Sketch a simple star schema for a business you know
* Explain why you might track history in a dimension and how
* Explain the trade-offs of SCD Type 1 vs. Type 2
* Understand a denormalized wide table or One Big Table is the pragmatic choice
* Understand how data modelling affects write simplicity, query speed, and warehouse spend.

This is a topic where reading and thinking matter as much as typing. Always draw out your models first.

</details>

<details>
<summary><strong>dbt</strong></summary>

#### Why it exists

Once you know SQL and data modeling, you run into a messy reality: writing SQL in a warehouse console doesn't scale. A team ends up with dozens of scheduled queries buried in database UIs, stored procedures no one dares touch, copy-pasted business logic across 15 dashboards, and no easy way to know which tables depend on which. If an analyst edits a column name, three downstream reports can silently break.

Over time, transformations written as scattered SQL scripts become hard to test, hard to document, hard to version and hard to understand. Nobody knows which script depends on which. dbt brings habits from software engineering, such as version control, tests and documentation, to SQL transformations.

#### What it is

dbt is an open-source (and cloud-hosted) transformation framework that sits on top of your data warehouse (like Snowflake, BigQuery, Databricks, or Redshift).

It is a tool that lets you write transformations as SQL “models,” and it works out the order to run them in. It adds Jinja templating and macros for reuse, built-in testing for things like uniqueness and missing values, and generated documentation. You will also hear about packages (shared building blocks) and dbt Cloud (a hosted service).

It is important to note that dbt does not move data or store data. It is a compiler and runner that takes your modular SQL SELECT statements (enhanced with a bit of Jinja templating), builds a dependency graph (DAG), and runs the right CREATE TABLE / CREATE VIEW / MERGE statements directly inside your warehouse.

#### How engineers use it

In modern ELT stacks, raw data is loaded into the warehouse first, and dbt then turns it into clean, modelled tables inside the warehouse. Teams review dbt changes like code, run tests automatically, and use the documentation to understand where each number comes from.

#### You are ready to move on when you can:

* Build a few connected models and explain how they depend on each other
* Organizes raw tables with sources and connects models cleanly using ref() across staging and mart layers.
* Configures materializations thoughtfully (view vs. table vs. incremental) and understands the cost/speed trade-off of each.
* Add tests and see how they fail on purpose
* Use a macro to avoid repeating yourself
* Generates and reads the dbt lineage graph and documentation
* Describe what dbt does and doesn’t do (it transforms data already in the warehouse; it doesn’t extract or load it)

Learn it after SQL and modelling. dbt is much easier to understand once you know what it’s automating.

</details>

## Part 7: Packaging and Automating

Once your code works on your computer, a new problem appears: making it work everywhere else, and keeping it working as it changes.

<details>
<summary><strong>Docker</strong></summary>

#### Why it exists

Every engineer eventually says the infamous phrase: “But it works on my machine.” Maybe you built a Python ingestion script on your Mac using Python 3.11 and a specific version of a database driver, and it runs flawlessly. Then you push it to a Linux cloud server running Python 3.9 with a missing system library, and the entire pipeline crashes.

Different operating systems, different library versions and different settings mean the same code behaves differently in different places. Docker exists to eliminate environment drift and setup headaches. It lets you package your code along with the exact operating system libraries, language version, and dependencies it needs into one portable box that runs the exact same way on your laptop, your teammate's laptop, and any cloud server.

#### What it is

Docker is an open-source platform that packages apps and their dependencies into lightweight, isolated boxes called containers so they run the same way on any machine.

Instead of manually installing matching runtimes, libraries, and system tools on every laptop or server, you ship one standardized bundle, fixing the issue we discussed in the "why" section above.

#### How engineers use it

Engineers use it to run tools like Postgres, Airflow or Airbyte locally without a painful installation process. It is also used to make a pipeline run identically on a laptop and a server, and to hand a teammate a project that starts with just one command.

To isolate conflicting dependencies. Running two different pipelines on the same machine that require incompatible versions of Python or libraries without them breaking each other.

#### You are ready to move on when you can:

* Fetch an image from Docker Hub and run it
* Write a clean Dockerfile for a small Python script
* Build an image, run it as a container, pass environment variables, and map a port so you can connect to a containerized database.
* Explain the difference between an image and a container
* Start a multi-container setup, such as an application plus a database, with Docker Compose
* Persist data with a volume and explain why you’d need to
* Debug a broken container by reading its logs and executing inside its shell

</details>

<details>
<summary><strong>CI/CD</strong></summary>

#### Why it exists

Once you have Git, SQL/dbt, Python, and Docker, you still have a fragile human bottleneck: manual checking and manual deployment. If a teammate opens a Pull Request to change a revenue table, you have to hope they remembered to run the tests locally on their laptop—and once it's merged, someone has to manually SSH into a server or click buttons to deploy the new code. Inevitably, someone forgets a step, pushes a syntax error on a Friday afternoon, and breaks Monday morning's dashboards.

CI/CD exists to automate trust and speed up safe delivery. It turns every code change into a repeatable, automated checklist so bugs get caught before they merge, and working code reaches production automatically without human copy-pasting.

#### What it is

CI/CD is a pair of automated practices usually implemented inside your Git platform (like GitHub Actions, GitLab CI, or Bitbucket Pipelines):

* CI (Continuous Integration): The automated `bouncer`. Every time you open or update a Pull Request, a temporary cloud runner pulls your code, runs linters, unit tests, and data checks, and gives you a green checkmark or a red X before anyone merges it.

* CD (Continuous Deployment / Delivery): The automated `conveyor belt`. The moment a PR is approved and merged into main, the same pipeline packages your code (e.g., builds a Docker image), deploys your updated dbt project or Python scripts, and pushes them safely to staging or production.

#### How engineers use it

In data engineering, CI/CD is not just about testing Python functions, it's about protecting live data warehouses and production pipelines. Day-to-day, you use it to:

* **Lint & Format Automatically:** Running fast checks (like `ruff` for Python or `sqlfluff` for SQL) on every PR so teams stop arguing about indentation and style in code reviews.

* **Run Automated Tests:** Executing pytest for Python extraction scripts and validating that DAGs or configs actually parse without syntax errors.

* **Run "Slim CI" for dbt:** Instead of rebuilding an entire 500-table warehouse on every Pull Request (which would take forever and cost a fortune), CI builds and tests only the models you modified and their immediate downstream dependencies in a temporary PR schema, then tears that schema down when the PR closes.

* **Build & Push Docker Images:** Automatically building a fresh Docker image when code merges to main, tagging it with the Git commit hash, and pushing it to a cloud registry (like Docker Hub).

#### You are ready to move on when you can:

* Write a basic YAML workflow file that triggers on `pull_request` and push to `main`. 
* Configure a CI job that sets up Python, installs dependencies, runs a `linter` or `test`, and blocks merging if a test fails.
* Store and reference secrets and environment variables safely inside your CI/CD platform instead of hardcoding credentials.
* Read a failed run’s logs and work out what went wrong
* Explain what you would want automated in a data project, and why

</details>

## Part 8: Moving and Orchestrating Data

So far you have learned to store, query, shape and package data. Now we make it flow, automatically and on time. You will notice that the 2 tools in this section has "Air" in their name 😀.

<details>
<summary><strong>Data integration, with Airbyte</strong></summary>

#### Why it exists

Before you can model data in SQL or transform it with dbt, you actually have to get it into your data warehouse. A typical company's data is scattered across dozens of places. Writing custom Python scripts from scratch for every single one means constantly fighting API rate limits, broken pagination, changing schemas, and expired authentication tokens.

Airbyte exists to solve the undifferentiated heavy lifting of data ingestion (the "EL" in ELT). Instead of wasting weeks reinventing the wheel to pull data from common sources, it gives you a library of pre-built, maintained connectors so you can spend your engineering time on infrastructure, modeling, quality, and business logic.

#### What it is

Airbyte is an open-source (and cloud-hosted) data integration platform built to extract raw data from sources and load it reliably into destinations.

Its core ideas are straightforward: a source is where data comes from, a destination is where it goes, a connection links the two, and a sync is a run that moves data. Connectors are the ready-made pieces that know how to talk to each system.

#### How engineers use it

In modern data teams, Airbyte replaces brittle one-off ingestion scripts with a centralized, monitored pipeline. Day-to-day, you use it to:

* **Configure Pre-Built Connectors:** Pointing Airbyte at a production database or SaaS API, picking which tables/streams to sync, and sending them to your warehouse's raw schema on a schedule (e.g., every hour or daily).
* **Choose the Right Sync Mode:** Setting up Full Refresh (re-loading a small lookup table) vs. Incremental Sync (only pulling new or updated rows using a cursor like `updated_at` so you save time and money). For relational databases, you can also configure `CDC (Change Data Capture)` to stream inserts, updates, and deletes in near real time.
* **Handle Schema Drift Automatically:** Configuring what happens when an upstream team adds or renames a column in Stripe or Postgres—so your pipeline either adapts safely or alerts you before breaking downstream dbt models.
* **Build Custom Connectors:** When an internal API or niche vendor doesn't have an existing connector, using Airbyte's Connector Builder (low-code YAML/UI) or Python CDK instead of starting from a blank script.

#### You are ready to move on when you can:

* Run Airbyte locally (using what you learned about Docker)
* Configure a source, a destination and a connection, and run a sync
* Explain why you would use a tool like this versus writing a Python script
* Explain the difference between Full Refresh, Incremental (Append vs. Deduped + History), and when to use each.
* Understand Change Data Capture (CDC) at a high level
* Read an Airbyte sync log to diagnose a common failure

**One honest note:** the concept matters more here than this specific tool. Other tools that solve the same problem exists, and you may end up with a different tool at your fisrt job.

</details>

<details>
<summary><strong>Orchestration, with Airflow</strong></summary>

#### Why it exists

Once you have Airbyte pulling raw data, Python scripts calling APIs, and dbt transforming tables, you need a way to make them run in the right order. One way to do this is to use Linux `cron` jobs: "Run Airbyte at 6:00 AM, run dbt at 6:30 AM, send the Slack report at 7:00 AM."

That works until Airbyte takes 40 minutes instead of 20. Now dbt runs on stale data, the Slack report sends wrong numbers, and if step 2 fails, you have no automatic retry, no alert, and no easy way to re-run just the failed part. Airflow exists to solve **scheduling**, **dependency management**, and **reliability** across complex multi-step data pipelines.

#### What it is

Apache Airflow is an open-source workflow orchestrator written in Python. It lets you describe a workflow in Python as a **DAG**, a set of **tasks** with **dependencies** that say what runs after what. Tasks use **operators** to do their actual work. Airflow’s scheduler decides what runs and when, workers execute the tasks, and a web interface lets you watch and debug runs. Its internals have been changing across versions, so check the architecture section of the current documentation rather than trusting any single diagram.

#### How engineers use it

In production data teams, Airflow is the central mission control for batch pipelines. Day-to-day, engineers use it to:

* **Author Pipelines as Code:** Writing Python DAG files that live in Git, get code-reviewed in Pull Requests, and deploy via CI/CD, just like application software.

* **Coordinate Dependencies Across Tools:** Chaining together heterogeneous systems so `dbt build` only starts after Airbyte finishes syncing Postgres and the Python API script succeeds.

* **Handle Failures & Retries Automatically:** Configuring tasks to retry 3 times with a x-minute delay if an API flakes out, and sending a Slack or PagerDuty alert only if it still fails.

* **Backfill Historical Data:** Easily re-running a pipeline for a past date range (for example, re-processing all of last month after fixing a bug in your business logic) without hacking your scripts.

* **Monitor via the Web UI:** Using Airflow's dashboard to see which pipelines are green, red, or running late, inspect task logs, and clear failed tasks with one click to restart from the point of failure.

#### You are ready to move on when you can:

* Write a DAG with several dependent tasks and run it
* Explain what each of the Airflow architecture components do
* Use variables and configuration instead of hard-coding values
* Explain the difference between logical_date (execution date) and the actual clock time a job runs
* Pass data between tasks
* Pass data safely into tasks using Jinja templates
* Find out why a task failed and rerun it
* Configure retries, retry delays, timeouts, and basic alerting callbacks on a task.

The best way to learn Airflow is to orchestrate a project you already built. Take your Python pipeline and your dbt models and schedule them together.

</details>

## Part 9: Moving to the Cloud

Everything you have built so far has probably lived on your own computer. That is the right place to start learning, but it is not where real data work happens. In a job, your pipelines run on machines you rent, in data centres you will never see, and you need to know how that world works.

<details>
<summary><strong>The Cloud</strong></summary>

#### Why it exists

Your laptop is great for learning SQL, writing Python scripts, and testing small Docker containers, until a real company shows up with 50 terabytes of data, 200 stakeholders hitting dashboards at 9:00 AM, and a pipeline that must run reliably 24/7 even when your laptop is closed. Buying, wiring, cooling, and securing physical servers in an office basement is slow, expensive, and impossible to scale up for a 10-minute spike in traffic.

The cloud exists to give data engineers on-demand, pay-as-you-go infrastructure. Instead of waiting months for IT to rack a new server, you can spin up practically unlimited storage and compute in seconds, and shut it down the moment your job finishes so you stop paying for it.

#### What it is

"The cloud" is simply someone else's massive, well-managed data center that you rent over the internet through a web console, CLI, or code.

Cloud platforms offer building blocks for data work: object storage for a **data lake**, managed databases, **data warehouses**, services for ETL and orchestration, and compute. **IAM** (identity and access management) controls who can do what, and a **data catalog** helps people find and understand the data.

A word of advice before you start: You do not need to learn all the three major cloud platforms (AWS, GCP, and Azure) at once. Pick the one most common in the jobs you are targeting and the place you want to work, and go deep. Learn the core building blocks because the fundamental concepts can be transferred across all three.

#### How engineers use it

Most production data work today runs on a cloud platform. Engineers store raw files in a data lake, load and model data in a warehouse, run jobs on managed compute, and use Python libraries to talk to all of it from code.

**Important note:** Set a spending alert before you experiment with anything. Every engineer has a story about a forgotten resource and a surprising bill, and it's better not to add yours.

#### You are ready to move on when you can:

Cloud is like a `many-in-one` tool because there are several services across different areas of cloud computing, so if you are not strategic with your learning you can get drown in its ocean. 

The simple strategy to mastering cloud is to understand the 4 foundational layers that every other services depends on:

* IAM (identity and access management)
* Networking
* Compute
* Storage

So you can move on when you:

* Understand the cloud fundamentals
* Understand services across the foundations mentioned above and how to implement them
* Run several data workloads on the cloud
* Understand cloud FinOps

</details>

<details>
<summary><strong>Terraform</strong></summary>

#### Why it exists

Once you move to the cloud, it is tempting to set everything up by clicking around in the AWS, GCP, or Azure web console ("ClickOps"). Imagine you create an S3 bucket, tweak an IAM permission, spin up a database, and adjust a firewall rule until everything finally work.

Six months later, your boss asks: "Can we build an exact copy of our production environment for staging?", now you can't remembers which 47 checkboxes were clicked. Worse, someone accidentally deletes a bucket or grants public access in the console, and there is no Git history showing who changed it or why.

Terraform exists to let you build, version, and replicate cloud infrastructure safely as code.

#### What it is

Terraform is an **open-source infrastructure-as-code (IaC)** tool. You describe the resources you want, and Terraform compares that to what exists and makes the changes. It tracks what it manages in a state file (which teams often store remotely so everyone shares it) and lets you group reusable pieces into modules.

#### How engineers use it

Day-to-day, data engineers use Terraform to:

* **Provision cloud resources:** Like defining object storage buckets, warehouse objects (Snowflake schemas, roles, warehouses, or BigQuery datasets) in Git.
* **Manage IAM & Permissions Cleanly:** Creating scoped IAM roles and service accounts right next to the pipelines that use them, so every permission grant goes through a Pull Request and code review instead of quick console clicks.
* **Spin Up Identical Environments (`dev`, `staging`, `prod`):** Using the exact same Terraform code with different variable files (`dev.tfvars`, `prod.tfvars`) so you can test a new pipeline in a safe sandbox that mirrors production.
* **Prevent Accidental Destruction:** Running `terraform plan` inside CI/CD Pull Requests so the team can see before merging whether a change will safely add a resource or accidentally destroy a production database.
* **Configure SaaS Data Tools:** Using Terraform providers to manage not just cloud infrastructure, but also tools like Airbyte, and Databricks in one consistent workflow.

#### You are ready to move on when you can:

* Explain Iac and Terraform fundamentals
* Provision cloud resources with Terraform
* Explain what Terraform state (`tfstate`) is and why teams store it in a remote backend instead of committing it to Git
* Use terraform `.tfvars` to separate a `dev` environment from `prod` without copy-pasting all your code
* Safely authenticate Terraform to cloud platforms without exposing secrets
* Write a simple module and reuse it

</details>


## Part 10: Big and Fast Data

Up to now, we have assumed data fits comfortably on one machine and arrives in tidy batches. Sometimes it doesn't. Sometimes there is so much of it that one machine can't process it in a reasonable time. Sometimes it never stops arriving, like clicks, payments or sensor readings, and waiting until tomorrow to look at it is too late.

<details>
<summary><strong>Spark</strong></summary>

#### Why it exists

Single-machine tools like Python, Pandas, or DuckDB are fast and convenient, right up until your dataset outgrows the memory (RAM) and CPU of a single server. When you need to join, clean, or aggregate hundreds of gigabytes (or terabytes) of clickstream logs, IoT events, or transaction history, a single laptop or VM either crashes with an `OutOfMemory` error or takes all night to finish.

Apache Spark exists to solve the limits of a single computer. It lets you write familiar SQL or Python logic once and automatically spread the heavy lifting across a cluster of dozens or hundreds of machines working in parallel.

#### What it is

Apache Spark is a distributed processing engine. Most people today work with its DataFrame and Spark SQL interfaces, which is familiar if you know pandas and SQL.

Under the hood, there are massive infrastructure concepts which are important to how Spark operates.

Spark can process both batch and streaming data.

#### How engineers use it

In modern stacks, engineers usually leverage managed platforms like Databricks, AWS EMR, or Google Cloud Dataproc to run Spark. Some teams also run and self-manage their Spark cluster on Kubernetes.

Day-to-day, engineers use it to:

* **Process Massive Files in a Data Lake:** Reading terabytes of raw JSON, CSV, or Parquet from object storage (S3/GCS), cleaning schemas, deduplicating records, and writing optimized Parquet or Delta/Iceberg tables back out.

* **Handle Complex or Unstructured Logic:** Tackling transformations that are awkward in pure SQL (like parsing deeply nested payloads, running custom Python logic, or integrating directly with machine learning feature pipelines).


#### You are ready to move on when you can:

* Explain why Spark is needed and what existed before it
* Understand Spark architecture
* Write a clean PySpark script that reads Parquet/CSV/JSON, selects/filters columns, joins two DataFrames, aggregates data, and writes partitioned Parquet back out.
* Explain the difference between Transformations (lazy) and Actions (eager), and why that matters for debugging.
* Understand Partitions and Shuffles (and why operations like `groupBy` and `join` are much more expensive than `filetr` and `select`).
* Use a **Broadcast Join** when joining a huge table with a tiny lookup table to avoid a costly shuffle.
* Implement Spark performance tuning
* Run Spark on cloud infrastruture
* Explain **when not to use Spark**

</details>

<details>
<summary><strong>Kafka</strong></summary>

#### Why it exists

Not all data arrives in tidy daily batches. Some arrives continuously, like clicks, payments and sensor readings, and needs to be handled as it happens. Kafka exists to move streams of events reliably between systems.

#### What it is

Apache Kafka is a distributed event-streaming platform. Producers write events to topics, topics are split into partitions, each event has an offset, and consumers (organised in consumer groups) read them. Kafka Connect moves data in and out of Kafka without custom code.

#### How engineers use it

Kaska is used as the backbone for real-time pipelines. Engineers use Kafka to:

* **Stream Events into the Data Lake/Warehouse:** Reading live JSON or Avro events from Kafka topics (using tools like Kafka Connect, Spark Structured Streaming, or Flink) and landing them in S3/Iceberg/Delta Lake or Snowflake/BigQuery in near realtime.
* **Power Change Data Capture (CDC):** Pairing Kafka with a tool like **Debezium** to capture every `INSERT`, `UPDATE`, and `DELETE` from a production database in real time, without hammering the database with heavy `SELECT` queries.
* **Decouple Producers from Consumers:** Letting one checkout service publish an `order_created` event once, while the analytics warehouse, fraud-detection service, and email notification service each independently read from the same topic without interfering with each other.
* **Enforce Data Contracts with Schemas:** Using a Schema Registry (typically with Avro or Protobuf) so an upstream app can't accidentally rename `user_id` to `userId` and silently break ten downstream consumers.

#### You are ready to move on when you can:

* Understand the fundamentals of stream processing
* Explain topics, partitions, offsets, consumer groups and other Kafka concepts in plain words
* Explain the Kafka architecture and components
* Run Kafka locally (e.g., via Docker or Kubernetes) and write a script to produce a message to a topic and consume it back
* Understand Consumer Lag and why it's the #1 metric you watch to know if a streaming pipeline is falling behind.
* Explain the difference between a traditional message queue (deletes after reading) and Kafka's durable log (multiple consumers can read independently and replay history)
* Run Kafka on cloud leveraging platforms like Confluent (They usually offer free credits)
* Explain the trade-offs between streaming and batch processing

</details>

## Soft Skills

The technical skills get you in the door, but the soft skills decide how far you go. That is the reality.

Data engineers don’t work alone. You sit between the people who create data and the people who use it, and a lot of your job is understanding both. Here are some of the skills you need to build alongside the technical ones:

* **Asking good questions:** Questions like “What decision will this data help you make?” would save weeks of building the wrong thing.
* **Communicating clearly:** Communication is a very important part of any career but it is especially important for data engineers. You will explain technical problems to people who are not technical, provide updates on projects and lead presentations. Make intentional efforts to improve your communication skills.
* **Writing things down:** Documentation, README files and clear commit messages are a kindness to your future self and your team. Always write things down.
* **Taking ownership:** When a something breaks, someone has to care. Be the person who does. It will scale your career quickly.
* **Giving and receiving feedback:** Code review will feel personal at first. It is not and remember the review is about your code not you. Getting your code/project reviewed and reviewing someone else's work is one of the fastest ways to improve.
* **Staying curious and humble:** Tools change constantly. The engineers who last are the ones who keep learning and say “I don’t know yet” without embarrassment.

You can practise all of these now, without a job: write READMEs for your projects, explain what you built to a friend, ask thoughtful questions in communities, and review someone else’s code when invited.

## A last word
You will feel stuck often, and you will sometimes feel behind. That feeling is part of learning something hard, not proof that you can’t. Go back to what you wrote in Part 2, keep your projects interesting enough to finish, and find people to learn with.

This field is built by people who kept going after the confusing days. We hope you will be one of them.
