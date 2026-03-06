## 40-Day Azure Data Factory (ADF) Plan

Each day is an expandable section with 10 subtopics.

---

<details>
<summary><strong>Day 1 – Introduction to Azure Data Factory</strong></summary>

- What Azure Data Factory is
- Typical ETL/ELT use cases
- Key components (pipelines, activities, datasets, linked services)
- Comparison with other ETL tools
- ADF vs Synapse vs Databricks roles
- Regions, subscriptions, and resource groups basics
- ADF pricing model overview
- ADF Studio UI overview (high-level)
- Permissions needed to work with ADF
- Creating a learning plan for your own environment

</details>

<details>
<summary><strong>Day 2 – Setting Up Azure & ADF Instance</strong></summary>

- Creating an Azure account or using existing one
- Creating a resource group for data projects
- Provisioning a new Data Factory instance
- Navigating to ADF Studio (portal vs direct link)
- Exploring main ADF Studio hubs (Author, Monitor, Manage)
- Verifying your permissions and access
- Setting up basic tags and naming conventions
- Creating a simple test pipeline
- Understanding ADF versioning model (Git vs live)
- Documenting your ADF environment setup

</details>

<details>
<summary><strong>Day 3 – Linked Services Basics</strong></summary>

- What linked services are and why they matter
- Creating a linked service to Azure Blob/ADLS
- Connection strings vs managed identities
- Testing connections safely
- Storing secrets in Key Vault (conceptual intro)
- Naming conventions for linked services
- Editing and updating linked services
- Understanding region and performance considerations
- Documenting each linked service purpose
- Planning linked services you’ll need for your mini-project

</details>

<details>
<summary><strong>Day 4 – Datasets & Data Stores</strong></summary>

- What datasets represent in ADF
- Creating datasets for files (CSV, Parquet)
- Creating datasets for SQL databases
- Schema import and manual schema definition
- Parameterizing dataset paths (folder, file)
- Dataset vs linked service responsibilities
- Previewing data in ADF
- Handling schema changes conceptually
- Following naming conventions for datasets
- Creating datasets needed for a simple copy scenario

</details>

<details>
<summary><strong>Day 5 – Copy Activity & Basic Pipeline</strong></summary>

- Understanding Copy activity purpose
- Source and sink configuration
- Mapping data between source and sink
- File formats and compression options
- Running copy activity in debug mode
- Monitoring activity run output
- Inspecting run details and errors
- Understanding throughput and performance settings
- Creating your first end-to-end copy pipeline
- Saving and documenting your first pipeline

</details>

<details>
<summary><strong>Day 6 – Pipeline Concepts & Activities Overview</strong></summary>

- What a pipeline represents logically
- Activity types (Data movement, Data flow, Control, etc.)
- Orchestration vs transformation activities
- Chaining multiple activities
- Success/failure/ completion dependencies
- Input/output datasets per activity
- Reusable pipeline design idea
- Common built-in activities overview
- Practical examples of multi-activity pipelines
- Planning a small multi-step pipeline design

</details>

<details>
<summary><strong>Day 7 – Triggers & Scheduling</strong></summary>

- What triggers are in ADF
- Schedule triggers (time-based)
- Tumbling window triggers basics
- Event-based triggers (storage events) high-level
- Configuring trigger start/end times
- Time zones and schedule considerations
- Associating triggers with pipelines
- Monitoring trigger runs
- Pausing and resuming triggers safely
- Designing schedules for your initial pipelines

</details>

<details>
<summary><strong>Day 8 – Parameters & Variables in Pipelines</strong></summary>

- Difference between parameters and variables
- Defining pipeline parameters
- Passing parameter values at trigger/run time
- Using variables within pipeline (set/append)
- Making activities dynamic with parameters
- Parameterizing dataset paths and connection info
- Reusing pipelines for different data sets
- Debugging parameter flows
- Documenting key parameters for each pipeline
- Refactoring an existing pipeline to use parameters

</details>

<details>
<summary><strong>Day 9 – Expressions & Dynamic Content</strong></summary>

- Expression syntax overview (`@{}` expressions)
- String interpolation and concatenation
- Functions for dates, strings, collections
- Accessing parameter and variable values
- Using dynamic content in file paths
- Using dynamic content in SQL queries
- Testing expressions with Debug mode
- Handling null or missing values in expressions
- Keeping expressions readable and maintainable
- Creating a few reusable expression snippets

</details>

<details>
<summary><strong>Day 10 – Control Flow: Conditions & Loops</strong></summary>

- `If Condition` activity
- `Switch` activity for multi-branch logic
- `ForEach` activity for looping over collections
- Iterating over lists of files or table names
- Nested control flow activities
- Handling branching success/failure paths
- Using `Until` activity (high-level)
- Logging branch decisions
- Designing a pipeline with conditional behavior
- Testing control flow paths thoroughly

</details>

<details>
<summary><strong>Day 11 – Mapping Data Flows: Overview</strong></summary>

- What Mapping Data Flows are
- Differences vs Copy activity
- Design-time vs debug-time clusters
- Common transformations (Select, Filter, Aggregate, Join)
- Visual design experience for data flows
- Data Flow debug sessions and cost
- Typical use cases for Mapping Data Flows
- Distinction between Data Flows and Databricks transforms
- Planning a small data flow for transformation
- Considering cost/performance while using Data Flows

</details>

<details>
<summary><strong>Day 12 – Mapping Data Flows: Basic Transformations</strong></summary>

- Creating a new Mapping Data Flow
- Adding a source and previewing data
- Adding Select and Filter transformations
- Adding Derived Column transformation
- Adding Aggregate transformation for summaries
- Adding Join transformation between two sources
- Debugging and viewing data at each step
- Publishing Data Flow and using it from a pipeline
- Monitoring Data Flow execution
- Documenting Data Flow logic

</details>

<details>
<summary><strong>Day 13 – Mapping Data Flows: Advanced Features</strong></summary>

- Conditional splits
- Surrogate key generation
- Lookup transformation
- Sorting and window functions (if applicable)
- Error row handling strategy
- Performance tuning options (partitioning)
- Reusable Data Flow patterns
- Using parameters in Data Flows
- Testing with different parameter values
- Capturing lessons learned about Data Flows

</details>

<details>
<summary><strong>Day 14 – Debugging & Monitoring Pipelines</strong></summary>

- Debug mode vs Triggered runs
- Inspecting activity output and error messages
- Using the Monitor hub in ADF Studio
- Filtering pipeline and activity runs
- Understanding run status and durations
- Retrying failed activities/pipelines
- Setting up alerts and notifications (concept)
- Logging important metadata in activities
- Creating a simple troubleshooting checklist
- Practicing with intentionally broken pipelines

</details>

<details>
<summary><strong>Day 15 – Integration Runtime (IR) Concepts</strong></summary>

- Types of Integration Runtime (Azure, Self-hosted, SSIS)
- When to use self-hosted IR
- Network connectivity and firewalls
- Performance considerations for IR
- Creating and configuring IR
- Linking IR to specific linked services
- High availability for self-hosted IR (intro)
- Monitoring IR health and metrics
- Costs associated with different IR types
- Documenting IR choices for your use cases

</details>

<details>
<summary><strong>Day 16 – Security & Managed Identities</strong></summary>

- Authentication options for ADF
- Managed identities concept
- Granting ADF access to storage and databases
- Role-based access control (RBAC) basics
- Storing secrets in Azure Key Vault
- Using Key Vault-backed linked services
- Auditing and logging access attempts
- Principle of least privilege for pipelines
- Reviewing security of existing linked services
- Documenting security model for your environment

</details>

<details>
<summary><strong>Day 17 – Git Integration & Source Control</strong></summary>

- Live mode vs Git mode in ADF
- Linking ADF to Azure Repos or GitHub
- Branching strategies for pipelines
- Saving and publishing changes via Git
- Code review process for pipeline changes
- Version history and rollback options
- Best practices for collaboration in teams
- Handling hotfixes and emergency changes
- Documenting your Git integration setup
- Practicing basic Git-based updates to a pipeline

</details>

<details>
<summary><strong>Day 18 – Dev/Test/Prod Environments</strong></summary>

- Need for separate environments
- Strategies: multiple factories vs one with branches
- Configuration differences across environments
- Parameterizing environment-specific settings
- Promotion workflow (Dev → Test → Prod)
- Approval processes for production deployments
- Testing before promoting pipelines
- Documenting environment topology
- Considering naming conventions across environments
- Planning how your mini-project would use multiple envs

</details>

<details>
<summary><strong>Day 19 – Reusability & Parameterization Patterns</strong></summary>

- Creating generic pipelines driven by parameters
- Reusable child pipelines
- Passing parameters from parent to child
- Parameterizing datasets and linked services
- Implementing pattern-based solutions (e.g. file copy templates)
- Reducing duplication across pipelines
- Organizing reusable components logically
- Maintaining parameter documentation
- Examples of reusability in real projects
- Refactoring an existing pipeline to be more reusable

</details>

<details>
<summary><strong>Day 20 – Incremental Loads & Watermarking</strong></summary>

- Full vs incremental load strategies
- Watermark columns (LastModified, ID, etc.)
- Storing and updating watermark values
- Using parameters and variables for watermarks
- Building incremental copy pipelines
- Handling late-arriving data scenarios
- Testing incremental logic carefully
- Logging watermark values for audits
- Avoiding duplicate processing
- Documenting incremental load design

</details>

<details>
<summary><strong>Day 21 – Error Handling & Retry Strategies</strong></summary>

- Activity retry configuration
- On-failure and on-completion dependencies
- Routing failures to notification or logging steps
- Using custom status flags in storage/DB
- Implementing “dead letter” patterns for bad data
- Separating transient vs persistent errors
- Monitoring error trends over time
- Designing robust failure-handling pipelines
- Writing a short runbook for pipeline failures
- Implementing error handling in your mini-project

</details>

<details>
<summary><strong>Day 22 – Logging & Operational Monitoring</strong></summary>

- Logs available in ADF (activity, pipeline, trigger)
- Integration with Azure Monitor and Log Analytics
- Creating simple dashboards and alerts
- Tracking SLAs and SLIs for pipelines
- Logging custom metrics (row counts, durations)
- Retention and compliance considerations
- Building a basic monitoring view for key pipelines
- Using tags and naming for easier monitoring
- Reviewing logs for your mini-project runs
- Documenting your monitoring approach

</details>

<details>
<summary><strong>Day 23 – Cost Management & Optimization</strong></summary>

- Cost drivers in ADF (data movement, data flow, execution time)
- Reducing unnecessary activity runs
- Choosing efficient data formats (Parquet vs CSV)
- Right-sizing data flow debug and execution
- Cleaning up unused resources
- Using budget and cost alerts in Azure
- Estimating monthly spend for your pipelines
- Documenting optimization opportunities
- Reviewing cost-related settings in your project
- Creating a short cost-optimization checklist

</details>

<details>
<summary><strong>Day 24 – Source Systems: SQL & Files</strong></summary>

- Connecting to Azure SQL/SQL Server
- Using queries vs table selection
- Handling stored procedures as sources/sinks
- Connecting to Blob/ADLS as file-based sources
- Handling folders and patterns for multiple files
- Dealing with schema drift (concept)
- Testing connectivity and throughput
- Choosing batch sizes and partitioning strategies
- Documenting each source system in mini-project
- Planning additional source integrations (e.g. SaaS APIs)

</details>

<details>
<summary><strong>Day 25 – Sink Targets: Data Lake & Warehouses</strong></summary>

- Writing to ADLS/Blob storage
- Choosing file formats for sinks
- Partitioning and folder structures
- Writing to Azure SQL Data Warehouse/Synapse
- Upsert/merge patterns (conceptual)
- Handling slow or strict sink systems
- Ensuring idempotent writes where possible
- Documenting target schemas and expectations
- Testing read-backs from sink tables/files
- Designing curated layer outputs for analytics

</details>

<details>
<summary><strong>Day 26 – Realistic Scenario Design: End-to-End Pipeline</strong></summary>

- Choosing a simple business scenario (e.g. sales analytics)
- Identifying raw sources and target model
- Designing pipeline stages (ingest, transform, load)
- Deciding which parts use Copy vs Data Flows vs external compute
- Planning schedule and dependencies
- Documenting business rules and logic
- Sketching data flow diagrams
- Defining KPIs for success (data freshness, quality)
- Planning error handling strategy
- Creating a project README outline

</details>

<details>
<summary><strong>Day 27 – Scenario Implementation: Ingestion Layer</strong></summary>

- Implementing pipelines to bring data from source to raw/staging
- Parameterizing source paths/tables
- Ensuring idempotency (e.g. partitioned by date)
- Logging row counts and file counts
- Setting up basic triggers for regular ingestion
- Testing ingestion with sample periods
- Handling partial failures cleanly
- Updating project documentation for ingestion
- Committing all ingestion-related definitions
- Reviewing ingestion performance and potential optimizations

</details>

<details>
<summary><strong>Day 28 – Scenario Implementation: Transformation Layer</strong></summary>

- Using Mapping Data Flows or external compute for transforms
- Implementing data cleaning and standardization
- Joining fact and dimension-like data
- Computing derived metrics and flags
- Handling slowly changing dimension-like patterns (basic)
- Writing outputs to curated/semantic layer
- Validating transformations with sample queries
- Documenting transformation logic and business rules
- Integrating transformation step into main pipeline
- Committing transformation definitions

</details>

<details>
<summary><strong>Day 29 – Scenario Implementation: Scheduling & Monitoring</strong></summary>

- Creating/reviewing triggers for end-to-end pipeline
- Ensuring dependencies and order of execution
- Testing pipelines with backfill scenarios
- Setting up monitoring views/dashboards
- Adding alerts for failures or SLA breaches
- Documenting run schedule and expectations
- Running controlled test runs across multiple days
- Reviewing logs and metrics for reliability
- Fine-tuning schedules and time windows
- Finalizing scenario implementation for presentation

</details>

<details>
<summary><strong>Day 30 – Documentation & Diagrams for ADF Project</strong></summary>

- Writing clear project README
- Describing architecture (sources, ADF, sinks)
- Including pipeline and data flow diagrams
- Documenting parameters and environment configs
- Documenting error handling and retry policies
- Listing prerequisites and deployment steps
- Adding runbooks for common issues
- Ensuring naming and tagging are consistent
- Exporting ARM templates conceptually (infra as code)
- Committing updated docs into source control

</details>

<details>
<summary><strong>Day 31 – Review & Strengthening Core ADF Skills</strong></summary>

- Reviewing linked services, datasets, pipelines
- Revisiting expression language and dynamic content
- Re-creating a small pipeline from scratch
- Debugging a few intentionally broken pipelines
- Reviewing security and managed identity concepts
- Checking understanding of IR and triggers
- Listing feature areas you’re strongest in
- Listing areas needing more practice
- Updating personal ADF cheat sheet
- Reflecting on how your design skills have improved

</details>

<details>
<summary><strong>Day 32 – Practice with New Scenarios</strong></summary>

- Designing a second smaller scenario (e.g. file-to-file copy with filter)
- Implementing with minimal Data Flows (if appropriate)
- Using parameters to make it reusable
- Adding triggers and monitoring
- Testing various edge cases
- Ensuring good logging and error handling
- Comparing this build to your earlier pipelines
- Identifying improvements in your process
- Saving scenario as another portfolio example
- Documenting lessons from second scenario

</details>

<details>
<summary><strong>Day 33 – Integration with Other Azure Services (Conceptual)</strong></summary>

- ADF with Databricks (trigger jobs, notebooks)
- ADF with Synapse pipelines comparison
- ADF with Functions and Logic Apps
- Integrating ADF with Power BI refresh workflows
- Data governance and Purview (high-level)
- Role of ADF in modern data platforms
- Designing multi-service architectures
- Trade-offs of using ADF vs other orchestrators
- Documenting reference architecture ideas
- Choosing 1–2 architectures to explore deeper later

</details>

<details>
<summary><strong>Day 34 – Code Quality & Maintainability</strong></summary>

- Naming and folder structure best practices
- Using annotations, descriptions in ADF UI
- Consistent parameter naming conventions
- Template-based pipeline patterns
- Avoiding tightly coupled designs
- Reviewing JSON representations (if exporting)
- Ensuring readability of complex expressions
- Creating team conventions and checklists
- Reviewing your project with maintainability lens
- Documenting coding standards and guidelines

</details>

<details>
<summary><strong>Day 35 – Interview & Real-World Question Practice</strong></summary>

- Common ADF interview questions
- Explaining ADF vs other ETL tools
- Whiteboard explanation of a pipeline you built
- Discussing incremental load, SCD, and partitioning
- Talking through failure handling and SLA management
- Answering questions on security and managed identities
- Designing a simple architecture on the fly
- Practicing concise answers for conceptual questions
- Writing notes with model answers
- Identifying topics to revise based on this practice

</details>

<details>
<summary><strong>Day 36 – Portfolio Preparation: ADF Project</strong></summary>

- Ensuring ADF project is clean in source control
- Screenshotting key pipeline and monitor views
- Ensuring README is beginner-friendly and clear
- Highlighting main features (parameters, triggers, error handling)
- Mentioning integration points (Synapse/ADB conceptually)
- Including diagrams for architecture and data flow
- Removing any secrets or environment-specific info
- Creating a short summary for your resume/LinkedIn
- Making the project easily clonable for demo
- Reviewing it as if you were a hiring manager

</details>

<details>
<summary><strong>Day 37 – Portfolio Preparation: Multiple Examples</strong></summary>

- Gathering smaller pipeline examples and templates
- Creating a mini “pattern library” repo or folder
- Documenting each pattern: when to use it
- Ensuring each example has quick setup instructions
- Adding links from main ADF project README
- Checking consistency in naming and docs
- Organizing examples for fast explanation in interviews
- Tagging or labeling examples by complexity level
- Ensuring no secrets or internal-only info is present
- Finalizing your ADF portfolio layout

</details>

<details>
<summary><strong>Day 38 – Cross-Skill Integration (ADF + PySpark + ADB)</strong></summary>

- Reviewing how ADF orchestrates PySpark jobs
- Reviewing how ADF triggers Databricks notebooks
- Designing a mini data platform with all three
- Thinking about data lake zones and standards
- Role of each tool in ELT vs ETL approaches
- Considering monitoring and logging across tools
- Considering DevOps and CI/CD integration
- Documenting at least one cross-tool architecture
- Identifying integration skills to deepen next
- Updating your broader Azure data engineering roadmap

</details>

<details>
<summary><strong>Day 39 – Final Review & Weak Area Reinforcement</strong></summary>

- Reviewing all notes and diagrams
- Identifying 2–3 features still not fully comfortable
- Revisiting docs or videos on those topics
- Creating small focused practice exercises
- Updating your ADF cheat sheet and runbooks
- Ensuring portfolio projects reflect your best work
- Practicing one more E2E walkthrough of your scenario
- Writing a concise summary of your ADF skills
- Planning next steps for advanced topics or certifications
- Reflecting on your 40-day journey with ADF

</details>

<details>
<summary><strong>Day 40 – Future Roadmap & Celebration</strong></summary>

- Defining 3–6 month advanced ADF/Data Integration goals
- Choosing certifications or courses if desired
- Updating resume/LinkedIn with ADF experience
- Sharing projects with community or mentors
- Joining Azure data engineering communities
- Planning regular practice and learning intervals
- Considering production-like personal projects
- Writing a final reflection post or journal entry
- Celebrating your progress and skills gained
- Committing to your next data engineering milestone

</details>

