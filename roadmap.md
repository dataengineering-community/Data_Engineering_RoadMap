# Data Engineering Roadmap
==========================

This roadmap is designed to help you navigate the world of data engineering, from the fundamentals to advanced topics. Whether you're a beginner or an experienced professional, this roadmap will guide you through the key concepts, tools, and technologies you need to master.

---

## 1. Data Engineering Fundamentals

**Goal:** Understand what data engineering is, the problems it solves and how data moves through a data platform.

<details>
<summary><strong>Introduction to Data Engineering</strong></summary>

- What data engineering is and why organisations need it
- The role and responsibilities of a data engineer
- How data engineering relates to data analytics, data science and software engineering
- Common data sources and data consumers
- Typical components of a modern data platform

</details>

<details>
<summary><strong>Data Engineering Lifecycle and Pipelines</strong></summary>

- Data generation, collection and ingestion
- Data storage and management
- Data transformation and serving
- ETL vs ELT
- Batch processing vs stream processing
- Pipeline dependencies and orchestration
- Data quality, observability and governance: introductory concepts
- Reliability, scalability and maintainability

</details>

<details>
<summary><strong>Data and Storage Fundamentals</strong></summary>

- Structured, semi-structured and unstructured data
- Files, databases and object storage
- Relational vs non-relational databases
- OLTP vs OLAP
- Data warehouses, data lakes and lakehouses
- Common data formats: CSV, JSON and Parquet

</details>

<details>
<summary><strong>Working as a Data Engineer</strong></summary>

- Translating business requirements into data requirements
- Reading technical documentation
- Problem solving and debugging
- Technical communication and collaboration
- Writing clear project documentation

</details>

---

## 2. Linux

**Goal:** Become comfortable using the command line and understand the basic operating-system concepts needed to develop and operate data applications.

<details>
<summary><strong>Linux and the Command Line</strong></summary>

- What Linux is and why it is widely used in data infrastructure
- Linux distributions, shells and terminals
- Navigating directories and working with files
- Viewing and searching file contents
- Copying, moving, renaming and deleting files
- Command help and manual pages
- Command history and tab completion

</details>

<details>
<summary><strong>Linux Filesystem and Permissions</strong></summary>

- Linux filesystem hierarchy
- Absolute and relative paths
- File types and directory structure
- File ownership and permissions
- Reading and changing permissions
- Users and groups
- Symbolic and hard links

</details>

<details>
<summary><strong>Working with Command-Line Utilities</strong></summary>

- Standard input, standard output and standard error
- Pipes and output redirection
- Searching with `grep` and `find`
- Text processing with `cut`, `sort`, `uniq`, `tr` and `awk` (introductory use)
- Inspecting files with `head`, `tail` and `less`
- Archiving and compressing files
- Environment variables

</details>

<details>
<summary><strong>Processes and System Basics</strong></summary>

- What a process is
- Listing and inspecting processes
- Foreground and background processes
- Starting and stopping processes
- Basic CPU, memory and disk inspection
- Package installation and management
- Exit codes and basic troubleshooting

</details>

<details>
<summary><strong>Basic Shell Scripting</strong></summary>

- Creating and running Bash scripts
- Variables and command-line arguments
- Conditional statements and loops
- Functions
- Exit codes and simple error handling
- Automating repetitive command-line tasks

</details>

---

## 3. Git and GitHub

**Goal:** Use version control confidently and collaborate on code in a way that reflects common software and data engineering workflows.

<details>
<summary><strong>Version Control and Git Fundamentals</strong></summary>

- Why version control is important
- Distributed version control and Git's basic model
- Repositories, working directory and staging area
- Tracking changes and reviewing diffs
- Commits and commit history
- `.gitignore` and repository configuration
- Restoring, reverting and undoing changes

</details>

<details>
<summary><strong>Branching and Collaboration</strong></summary>

- Creating, switching and deleting branches
- Merging branches
- Understanding and resolving merge conflicts
- Rebase: what it does and when to use it
- Remote repositories
- Fetching, pulling and pushing changes
- Basic branching workflows

</details>

<details>
<summary><strong>GitHub Collaboration</strong></summary>

- Creating and managing repositories
- Forking and cloning repositories
- Pull requests and code reviews
- Issues and basic project tracking
- Repository visibility and access permissions
- Writing useful README files
- Keeping credentials and secrets out of repositories

</details>

---

## 4. SQL

**Goal:** Develop strong SQL skills for querying, transforming and investigating data in relational databases. SQL is a core skill for data engineering and deserves sustained practice.

<details>
<summary><strong>Relational Database Fundamentals</strong></summary>

- Tables, rows, columns and schemas
- Data types
- Primary keys and foreign keys
- Relationships and constraints
- Relational database concepts
- Introduction to PostgreSQL
- Creating and connecting to a local database

</details>

<details>
<summary><strong>Writing SQL Queries</strong></summary>

- `SELECT` and column expressions
- Filtering with `WHERE`
- Sorting with `ORDER BY`
- Limiting results
- Distinct values
- Aggregate functions
- `GROUP BY` and `HAVING`
- `CASE` expressions
- Handling `NULL` values
- Date, time and string functions

</details>

<details>
<summary><strong>Joins and Combining Data</strong></summary>

- Primary and foreign key relationships
- `INNER JOIN`
- `LEFT JOIN`
- `RIGHT JOIN` and `FULL OUTER JOIN`
- `CROSS JOIN`
- Self joins
- Joining multiple tables
- Understanding duplicate rows and join cardinality

</details>

<details>
<summary><strong>Intermediate SQL</strong></summary>

- Subqueries
- Common Table Expressions (CTEs)
- Window functions
- Ranking and analytical functions
- Set operations: `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT`
- Conditional aggregation
- Working with JSON data

</details>

<details>
<summary><strong>Creating and Managing Database Objects</strong></summary>

- Creating and altering tables
- Inserting, updating and deleting data
- Views
- Indexes: purpose and basic usage
- Transactions
- ACID properties
- Basic database permissions

</details>

<details>
<summary><strong>SQL Performance and Data Investigation</strong></summary>

- Understanding how a query is executed at a high level
- Reading basic query execution plans with `EXPLAIN`
- Identifying inefficient queries
- Understanding the role of indexes
- Avoiding unnecessary data scans and joins
- Investigating unexpected or poor-quality results

</details>

---

## 5. Python

**Goal:** Write readable, reusable Python programs that can extract, validate, transform and load data, interact with databases and APIs, and be tested and maintained.

<details>
<summary><strong>Python Programming Fundamentals</strong></summary>

- Variables and built-in data types
- Operators and expressions
- Conditional statements
- Loops and iteration
- Functions and arguments
- Return values and scope
- Modules and packages
- Imports and using third-party libraries
- Error and exception handling

</details>

<details>
<summary><strong>Core Data Structures</strong></summary>

- Lists and tuples
- Dictionaries and sets
- Strings and common string operations
- Mutability and immutability
- Comprehensions
- Iterables and iterators
- Generators: basic use cases

</details>

<details>
<summary><strong>Working with Files and Data</strong></summary>

- Reading and writing files
- Working with CSV and JSON
- Working with paths and directories
- Handling dates and times
- Understanding encodings
- Working with larger files in chunks
- Introduction to Pandas for tabular data manipulation

</details>

<details>
<summary><strong>Python for Data Integration</strong></summary>

- Making HTTP requests
- Understanding API endpoints, methods, headers and status codes
- Working with JSON API responses
- Pagination and basic rate-limit handling
- Connecting to relational databases
- Executing SQL from Python
- Extracting, transforming and loading data
- Basic data validation and handling missing or malformed records

</details>

<details>
<summary><strong>Writing Maintainable Python</strong></summary>

- Organising code into modules and packages
- Writing reusable functions
- Basic object-oriented programming: classes, objects and methods
- Virtual environments and dependency management
- Configuration and environment variables
- Logging
- Debugging
- Type hints
- Unit testing with a testing framework
- Writing clear docstrings and project documentation

</details>

---

## 6. Data Modelling

**Goal:** Understand how to organise data for reliable querying and analytical use, particularly in a data warehouse.

<details>
<summary><strong>Data Modelling Fundamentals</strong></summary>

- What data modelling is and why it matters
- Conceptual, logical and physical data models
- Entities, attributes and relationships
- Primary keys, foreign keys and surrogate keys
- Normalisation and denormalisation
- Understanding table grain

</details>

<details>
<summary><strong>Dimensional Modelling</strong></summary>

- Facts and dimensions
- Fact tables and dimension tables
- Star and snowflake schemas
- Fact table grain
- Measures and dimensions
- Surrogate keys and natural keys
- Role-playing and conformed dimensions
- Slowly Changing Dimensions (SCD), especially Types 1 and 2

</details>

<details>
<summary><strong>Applying Data Models</strong></summary>

- Translating business questions into a data model
- Identifying facts, dimensions and their relationships
- Choosing an appropriate grain
- Handling historical changes
- Designing a simple analytical star schema

</details>

---

## 7. DBT

**Goal:** Use dbt to develop, test, document and manage SQL-based transformations in a data warehouse.

<details>
<summary><strong>DBT Fundamentals</strong></summary>

- What dbt does and where it fits in ELT
- dbt Core vs dbt Cloud
- Project structure and configuration
- Models and SQL transformations
- Sources and the `source` function
- The `ref` function and model dependencies
- Materialisations: views, tables and incremental models
- Running and building models
- Seeds

</details>

<details>
<summary><strong>Testing and Documentation</strong></summary>

- Built-in data tests
- Not-null, unique, relationships and accepted-values tests
- Singular and generic tests
- Source freshness
- Generating and viewing dbt documentation
- Documenting models and columns

</details>

<details>
<summary><strong>Reusable and Incremental Transformations</strong></summary>

- Jinja fundamentals
- Variables
- Macros
- Packages
- Snapshots and historical tracking
- Incremental model fundamentals
- Model selection and execution
- Basic hooks

</details>

<details>
<summary><strong>Developing and Deploying DBT Projects</strong></summary>

- Managing environments and profiles
- Managing projects with Git
- Development vs production environments
- Running dbt in automated workflows
- Basic CI/CD for dbt
- Understanding and troubleshooting common dbt errors

</details>

---

## 8. Docker

**Goal:** Understand containerisation and use Docker to package and run data applications and their dependencies consistently.

<details>
<summary><strong>Containerisation Fundamentals</strong></summary>

- What containers are and why they are useful
- Containers vs virtual machines
- Docker architecture: client, daemon and engine
- Images vs containers
- Container lifecycle

</details>

<details>
<summary><strong>Docker Images and Dockerfiles</strong></summary>

- Understanding image layers
- Reading and writing Dockerfiles
- Common Dockerfile instructions
- Building, tagging and running images
- Image registries
- Managing image versions
- Basic image optimisation and multi-stage builds

</details>

<details>
<summary><strong>Container Storage and Networking</strong></summary>

- Container filesystems
- Volumes and bind mounts
- Data persistence
- Container ports and port mapping
- Docker networks
- Communication between containers

</details>

<details>
<summary><strong>Docker Compose</strong></summary>

- Why multi-container applications are needed
- Compose services and configuration
- YAML fundamentals
- Service dependencies
- Networks and volumes
- Environment variables and configuration
- Starting, stopping and inspecting a Compose application

</details>

<details>
<summary><strong>Running Data Applications in Docker</strong></summary>

- Containerising a simple Python application
- Running PostgreSQL in a container
- Connecting application containers to databases
- Managing configuration without baking secrets into images
- Inspecting logs and troubleshooting containers
- Creating a reproducible local data engineering environment

</details>

---

## 9. CI/CD

**Goal:** Understand how code changes are automatically checked, tested and delivered, and apply these practices to data engineering projects.

<details>
<summary><strong>CI/CD Fundamentals</strong></summary>

- What Continuous Integration means
- Continuous Delivery vs Continuous Deployment
- Why automated testing and deployment matter
- Typical CI/CD pipeline stages
- Build, test and deployment workflows
- Development, staging and production environments

</details>

<details>
<summary><strong>GitHub Actions</strong></summary>

- Workflows, events and triggers
- Jobs and steps
- Actions and runners
- Workflow configuration using YAML
- Environment variables and secrets
- Job dependencies
- Artifacts and caching
- Workflow permissions
- Reading logs and troubleshooting failed workflows

</details>

<details>
<summary><strong>CI/CD for Data Engineering Projects</strong></summary>

- Running Python tests automatically
- Linting and basic code quality checks
- Validating SQL and dbt projects
- Building Docker images
- Managing deployment configuration
- Understanding automated deployment workflows
- Protecting credentials and secrets

</details>

---

## 10. Data Integration

**Goal:** Understand how data is moved between systems and use a data integration tool to build and operate basic ingestion workflows.

<details>
<summary><strong>Data Integration Fundamentals</strong></summary>

- What data integration is
- Source and destination systems
- Batch ingestion
- Full refresh vs incremental loading
- Change Data Capture (CDC): introductory concepts
- Connectors and connection configuration
- Schema discovery and schema changes
- Data ingestion reliability and failure handling

</details>

<details>
<summary><strong>Airbyte Fundamentals</strong></summary>

- What Airbyte does and where it fits in a data platform
- Airbyte architecture at a high level
- Sources, destinations and connections
- Connectors
- Connection configuration
- Sync modes
- Full refresh and incremental sync
- Append and deduped append
- Cursor fields and primary keys
- Schema discovery and propagation

</details>

<details>
<summary><strong>Running and Managing Airbyte</strong></summary>

- Running Airbyte locally with Docker
- Configuring source and destination connectors
- Creating and running connections
- Scheduling synchronisations
- Monitoring sync jobs
- Understanding logs and troubleshooting failures
- Basic understanding of how synchronisation works internally

</details>

---

## 11. Orchestration

**Goal:** Understand workflow orchestration and use Apache Airflow to schedule, coordinate, monitor and troubleshoot data pipelines.

<details>
<summary><strong>Orchestration Fundamentals</strong></summary>

- What workflow orchestration is
- Scheduling vs orchestration
- Directed Acyclic Graphs (DAGs)
- Tasks and dependencies
- Scheduling and execution
- Retries and failure handling
- Idempotency
- Backfills and catchup
- Monitoring workflow execution

</details>

<details>
<summary><strong>Apache Airflow Fundamentals</strong></summary>

- What Airflow does and where it fits in a data platform
- Airflow architecture at a high level
- DAGs and DAG runs
- Tasks and task instances
- Operators and TaskFlow API
- Task dependencies
- Scheduling and timetables
- Executors: what they do and why different types exist
- XComs
- Variables and Connections

</details>

<details>
<summary><strong>Developing Airflow DAGs</strong></summary>

- Creating and structuring DAGs
- Defining tasks and dependencies
- Configuring retries and timeouts
- Using hooks and operators to interact with external systems
- Sensors and deferrable operators: introductory understanding
- Task groups
- Dynamic task mapping: introductory understanding
- Parameterising workflows
- Testing and debugging DAGs

</details>

<details>
<summary><strong>Operating Airflow</strong></summary>

- Understanding the scheduler, DAG processor, API server, executor, workers and metadata database
- Running Airflow locally for development
- Managing connections and secrets
- Reading task logs
- Monitoring DAG and task status
- Troubleshooting failed tasks
- Managing DAG code with Git
- Basic deployment and configuration concepts

</details>

---

## 12. Cloud

**Goal:** Understand the cloud infrastructure and services that support data platforms. Learn the common concepts first, then apply them using one cloud provider.

<details>
<summary><strong>Cloud Computing Fundamentals</strong></summary>

- What cloud computing is
- IaaS, PaaS and SaaS
- Public, private and hybrid cloud
- Regions and availability zones
- Shared responsibility model
- Managed services vs self-managed infrastructure
- Basic cloud pricing and cost awareness

</details>

<details>
<summary><strong>Identity and Access Management (IAM)</strong></summary>

- Authentication vs authorisation
- Users, groups and roles
- Policies and permissions
- Service accounts and workload identities
- Least privilege principle
- Managing access to cloud resources
- Secrets and credential management

</details>

<details>
<summary><strong>Networking and Virtual Private Cloud (VPC)</strong></summary>

- Networking fundamentals: IP addresses, CIDR and subnetting
- What a VPC is and why it is needed
- Public and private subnets
- Routing tables and routes
- Internet gateways
- NAT gateways
- Firewall rules and security groups
- Network access control lists
- DNS fundamentals
- Private vs public IP addresses
- Connectivity between cloud resources
- Basic network troubleshooting

</details>

<details>
<summary><strong>Compute</strong></summary>

- What cloud compute is
- Virtual machines and machine images
- Instance types and sizing
- CPU, memory and storage considerations
- Starting, stopping and managing compute instances
- SSH and remote access
- Autoscaling fundamentals
- Containers and managed container services: introductory concepts
- Serverless compute fundamentals
- Choosing an appropriate compute option for a workload

</details>

<details>
<summary><strong>Cloud Storage and Data Lakes</strong></summary>

- Object storage fundamentals
- Buckets and objects
- Storage classes and lifecycle policies
- Data lake architecture
- Raw, staging and curated data zones
- Data formats: CSV, JSON, Parquet and Avro
- Partitioning and compression
- Access control for stored data

</details>

<details>
<summary><strong>Cloud Databases and Data Warehousing</strong></summary>

- Managed relational database services
- Connecting to cloud databases
- Database backups and recovery
- Cloud data warehouse fundamentals
- Compute and storage separation
- Loading data into a warehouse
- Querying and managing warehouse data
- Basic performance and cost considerations

</details>

<details>
<summary><strong>Cloud Data Engineering Services</strong></summary>

- Managed data integration and ETL services
- Managed orchestration services
- Managed Spark and distributed processing services
- Data catalog and metadata services
- Cloud monitoring and logging
- Basic cloud security and cost management

</details>

---

## 13. Spark

**Goal:** Understand the fundamentals of distributed data processing and use Apache Spark to process data beyond the limits of a single-machine workflow.

<details>
<summary><strong>Distributed Computing Fundamentals</strong></summary>

- Why distributed processing is needed
- Parallel vs distributed computing
- Horizontal vs vertical scaling
- Partitioning data across workers
- Distributed execution and coordination
- Fault tolerance at a high level
- Data shuffling and data locality

</details>

<details>
<summary><strong>Apache Spark Fundamentals</strong></summary>

- What Spark is and when to use it
- Spark architecture
- Driver and executors
- Spark applications, jobs, stages and tasks
- Spark sessions
- Cluster execution at a high level
- Local vs cluster mode

</details>

<details>
<summary><strong>Working with Spark DataFrames and SQL</strong></summary>

- Creating and reading DataFrames
- DataFrame transformations and actions
- Filtering, selecting and aggregating data
- Joining DataFrames
- Spark SQL
- Reading and writing common file formats
- Understanding lazy evaluation
- RDDs: purpose and basic concepts

</details>

<details>
<summary><strong>Basic Spark Performance Concepts</strong></summary>

- Partitions and repartitioning
- Narrow and wide transformations
- Shuffles
- Caching and persistence
- Data skew: introductory concepts
- Reading basic execution plans
- Understanding why some Spark operations are expensive

</details>

---

## 14. Terraform

**Goal:** Understand Infrastructure as Code and use Terraform to define and provision basic cloud infrastructure in a repeatable way.

<details>
<summary><strong>Infrastructure as Code Fundamentals</strong></summary>

- What Infrastructure as Code is
- Declarative vs imperative infrastructure
- Why infrastructure should be version controlled
- Terraform architecture
- Providers, resources and data sources
- Terraform workflow: init, plan, apply and destroy

</details>

<details>
<summary><strong>Terraform Configuration</strong></summary>

- HashiCorp Configuration Language (HCL)
- Terraform project structure
- Variables and outputs
- Local values
- Resource references and dependencies
- Expressions and basic functions
- Data sources
- Managing configuration for different environments

</details>

<details>
<summary><strong>Terraform State and Modules</strong></summary>

- What Terraform state is
- Understanding the state file
- Local and remote state
- Remote backends and state locking
- Introduction to Terraform modules
- Module structure and reusability
- Module inputs and outputs
- Using existing modules

</details>

<details>
<summary><strong>Terraform for Cloud Infrastructure</strong></summary>

- Provisioning basic networking resources
- Provisioning compute resources
- Provisioning storage resources
- Managing IAM resources
- Managing infrastructure changes safely
- Keeping Terraform configuration in Git
- Basic Terraform security and best practices

</details>

---

## 15. Kafka

**Goal:** Understand event streaming and the core concepts behind Apache Kafka. Develop enough practical knowledge to work with producers, consumers and topics.

<details>
<summary><strong>Messaging and Event Streaming Fundamentals</strong></summary>

- What messaging systems are
- Message queues vs event streaming
- Publish-subscribe pattern
- Event-driven architecture
- Producers and consumers
- Message delivery guarantees
- At-most-once and at-least-once delivery

</details>

<details>
<summary><strong>Apache Kafka Fundamentals</strong></summary>

- What Kafka is and common use cases
- Kafka architecture
- Brokers and clusters
- Topics and partitions
- Producers and consumers
- Consumer groups
- Offsets
- Message keys
- Replication and fault tolerance

</details>

<details>
<summary><strong>Working with Kafka</strong></summary>

- Creating and managing topics
- Producing messages
- Consuming messages
- Consumer group behaviour
- Managing consumer offsets
- Serialisation and deserialisation
- Basic error handling and retries
- Understanding consumer lag

</details>

<details>
<summary><strong>Kafka Ecosystem and Operations</strong></summary>

- Kafka Connect: purpose and basic concepts
- Source and sink connectors
- Schema management and schema evolution
- Monitoring Kafka at a basic level
- Kafka security fundamentals
- Introduction to Kafka Streams

</details>

---

## 16. Optional: Kubernetes

**Goal:** Understand the basics of container orchestration and how Kubernetes can be used to deploy and operate data engineering workloads. Kubernetes is useful for some roles and platforms, but it is not a prerequisite for every entry-level data engineering position.

<details>
<summary><strong>Kubernetes Fundamentals and Architecture</strong></summary>

- What Kubernetes is and why container orchestration is needed
- Kubernetes cluster architecture
- Control plane and worker nodes
- API server, scheduler and controller manager
- etcd
- Kubelet and container runtime

</details>

<details>
<summary><strong>Core Kubernetes Objects</strong></summary>

- Pods
- Deployments and ReplicaSets
- Services
- Namespaces
- Labels and selectors
- ConfigMaps and Secrets
- Jobs and CronJobs

</details>

<details>
<summary><strong>Storage, Configuration and Resources</strong></summary>

- Persistent Volumes and Persistent Volume Claims
- Storage Classes
- Resource requests and limits
- Environment and application configuration
- Liveness and readiness probes

</details>

<details>
<summary><strong>Basic Kubernetes Operations</strong></summary>

- Deploying and inspecting applications
- Viewing logs and troubleshooting pods
- Scaling workloads
- Basic service networking
- Helm fundamentals
- Basic access control and security concepts

</details>

---
