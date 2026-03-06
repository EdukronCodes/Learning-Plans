## 40-Day Azure DevOps Plan

Each day is an expandable section with 10 subtopics.

---

<details>
<summary><strong>Day 1 – Azure DevOps Overview</strong></summary>

- What Azure DevOps is (services bundle)
- Key services: Boards, Repos, Pipelines, Test Plans, Artifacts
- Comparing Azure DevOps to GitHub, GitLab, etc.
- Typical use cases (CI/CD, project management)
- Organizations and projects concepts
- Security and access control basics
- Regions and data residency (high-level)
- Understanding DevOps culture and principles
- Where Azure DevOps fits in your workflow
- Creating a personal learning goal for this 40-day plan

</details>

<details>
<summary><strong>Day 2 – Setting Up Organization & Project</strong></summary>

- Creating an Azure DevOps organization
- Creating a new project
- Choosing visibility (public/private)
- Understanding project settings
- Basic permission roles
- Connecting Azure DevOps to Azure subscription (high-level)
- Navigating the main hubs (Boards, Repos, Pipelines)
- Setting basic project description and README
- Inviting collaborators (optional)
- Documenting your initial project configuration

</details>

<details>
<summary><strong>Day 3 – Azure Repos & Git Basics</strong></summary>

- Initializing a repository in Azure Repos
- Cloning repo to local machine
- Basic Git commands (clone, add, commit, push, pull)
- Branch creation and checkout
- .gitignore and repo cleanliness
- Commit message best practices
- Viewing history and commits in Azure Repos UI
- Creating your first repo and committing a simple project
- Pushing code to main/master branch
- Documenting workflow steps for future reference

</details>

<details>
<summary><strong>Day 4 – Branching Strategies & Pull Requests</strong></summary>

- Why use branches in a team
- Common strategies (GitFlow, trunk-based high-level)
- Feature branches and hotfix branches
- Creating a pull request (PR) in Azure Repos
- Adding reviewers and reviewers’ permissions
- Viewing diffs and discussion on PRs
- Merge options and conflict resolution basics
- Using PR templates (concept)
- Recording your preferred branch strategy
- Practicing a small PR from feature branch to main

</details>

<details>
<summary><strong>Day 5 – Branch Policies & Code Quality Gates</strong></summary>

- Branch policies overview
- Requiring PR reviews before merge
- Status checks and build validations
- Minimum number of reviewers
- Enforcing linked work items
- Limiting who can push directly to certain branches
- Setting up policies on main/develop branches
- Testing policy behavior with a sample PR
- Balancing strictness vs team velocity
- Documenting chosen branch policy configuration

</details>

<details>
<summary><strong>Day 6 – Pipelines Overview (Classic vs YAML)</strong></summary>

- Build vs release vs multi-stage pipelines
- Classic editor vs YAML pipelines
- Pros and cons of each approach
- Pipeline stages, jobs, and tasks concepts
- Understanding pipeline agents and pools
- Hosted vs self-hosted agents overview
- Exploring pipeline examples in Azure DevOps
- Choosing YAML as long-term direction (recommended)
- Creating your first simple pipeline from template
- Documenting decisions about pipeline style

</details>

<details>
<summary><strong>Day 7 – Creating a Simple YAML Build Pipeline</strong></summary>

- Creating `azure-pipelines.yml` in repo
- Defining trigger on `main` branch
- Specifying agent pool and VM image
- Adding basic steps (checkout, build)
- Using built-in tasks for .NET/Node (or your stack)
- Running first pipeline and checking logs
- Fixing common YAML indentation errors
- Viewing pipeline results in UI
- Committing working YAML pipeline
- Documenting how to rerun or modify the pipeline

</details>

<details>
<summary><strong>Day 8 – Pipeline Variables & Templates</strong></summary>

- Global variables vs variable groups (intro)
- Defining variables in YAML
- Using variables in pipeline steps
- Securing secrets as secrets in variable groups
- Variable scoping and overriding
- Basic YAML templates concept
- Importing templates in pipeline definitions
- Organizing shared steps in templates
- Documenting variable naming conventions
- Refactoring pipeline to use variables for key settings

</details>

<details>
<summary><strong>Day 9 – Build Artifacts & Publishing</strong></summary>

- What artifacts are and why they’re needed
- Publishing build artifacts in YAML
- Artifact naming best practices
- Downloading artifacts in multi-stage pipelines
- Storing application packages, test results
- Retention policy considerations
- Viewing artifacts in pipeline UI
- Testing artifact use in another job/stage
- Documenting your artifact strategy
- Ensuring artifacts are small and meaningful

</details>

<details>
<summary><strong>Day 10 – Release Pipelines & Environments</strong></summary>

- Concept of release vs build
- Classic release pipelines overview
- Multi-stage YAML pipelines for CI/CD
- Environments (Dev/Test/Prod) in Azure DevOps
- Approvals and checks at environment level
- Deploying to simple targets (web apps, etc.)
- Managing configuration per environment
- Viewing deployment history
- Deciding between classic releases and YAML multi-stage
- Sketching your environment and release strategy

</details>

<details>
<summary><strong>Day 11 – Azure Boards Overview</strong></summary>

- Work items, epics, features, user stories, tasks, bugs
- Processes (Agile, Scrum, Basic)
- Backlog and sprint views
- Kanban boards basics
- Work item relationships (parent/child, related)
- Linking work items to commits and PRs
- Customizing columns and swimlanes (intro)
- Using queries to filter work items
- Creating a simple backlog for your practice project
- Documenting how you’ll use Boards personally

</details>

<details>
<summary><strong>Day 12 – Sprint Planning & Boards Usage</strong></summary>

- Creating a sprint in Azure Boards
- Adding work items to sprint
- Estimation fields (Story Points) basics
- Organizing work by priority
- Moving items on the board (To Do/In Progress/Done)
- Daily stand-up usage of Boards
- Tracking progress with built-in charts
- Closing and completing a sprint (intro)
- Running a small simulated sprint for your project
- Reflecting on how Boards supports your workflow

</details>

<details>
<summary><strong>Day 13 – Test Plans Overview (Optional/Conceptual)</strong></summary>

- Role of manual testing in DevOps
- Test Plans hub high-level
- Test suites and test cases
- Linking test cases to requirements
- Running manual test sessions
- Recording results and bugs
- Integrating with pipelines (test reports)
- When to use Test Plans vs simpler approaches
- Considering Test Plans for regulated environments
- Deciding how much to use Test Plans in your context

</details>

<details>
<summary><strong>Day 14 – Azure Artifacts Overview</strong></summary>

- What Artifacts provide (package feeds)
- Supported package types (NuGet, npm, etc.)
- Creating a feed for your org/project
- Publishing a package from pipeline
- Consuming packages in builds
- Versioning strategies for shared libraries
- Retention and cleanup of old packages
- When to use Artifacts vs public registries
- Setting up a small example (if relevant to your stack)
- Documenting Artifact usage for your team

</details>

<details>
<summary><strong>Day 15 – CI/CD for a Simple Application (Design)</strong></summary>

- Choosing a small app to automate (web API, SPA, etc.)
- Defining CI pipeline goals (build, test, lint)
- Defining CD pipeline goals (deploy to Dev/Test)
- Mapping environments (Dev/Test/Prod)
- Identifying infrastructure (App Service, container, etc.)
- Deciding triggers (on push, on PR, scheduled)
- Considering approvals and checks
- Drawing a simplified CI/CD diagram
- Creating Azure resources (concept/actual) planning
- Writing README section for the planned pipeline

</details>

<details>
<summary><strong>Day 16 – CI Implementation: Build & Test</strong></summary>

- Updating YAML pipeline for full build + unit tests
- Running tests and capturing results in Azure DevOps
- Failing pipeline on test failures
- Including lint/format checks if desired
- Using multiple jobs or stages when helpful
- Configuring pipeline status badges for README
- Running pipeline on PRs (PR validation)
- Reviewing pipeline logs and debugging issues
- Committing stable CI pipeline config
- Documenting how CI works for your app

</details>

<details>
<summary><strong>Day 17 – CD Implementation: Deploy to Dev</strong></summary>

- Choosing deployment target (App Service, container, etc.)
- Adding deploy stage to YAML pipeline
- Using appropriate tasks (Azure Web App, CLI, etc.)
- Configuring service connections securely
- Deploying artifacts from build stage
- Verifying deployment in Dev environment
- Handling environment-specific configs
- Rolling back failed deployments (concept)
- Documenting Dev deployment steps
- Committing working CD pipeline

</details>

<details>
<summary><strong>Day 18 – CD Implementation: Multi-Stage & Approvals</strong></summary>

- Adding Test/Prod stages in YAML
- Configuring approvals and checks for higher environments
- Using environment-specific variables and secrets
- Manual vs automatic promotion
- Simulating a deployment promotion from Dev to Test
- Implementing simple health checks post-deploy
- Logging deployment details for audit
- Considering blue/green or canary deployment patterns (concept)
- Documenting multi-stage release strategy
- Testing multi-stage pipeline end-to-end

</details>

<details>
<summary><strong>Day 19 – Variables, Variable Groups & Key Vault</strong></summary>

- Defining variables in pipeline vs variable groups
- Securing secrets in variable groups
- Linking variable groups to YAML pipelines
- Integrating with Azure Key Vault (secret retrieval)
- Scoping variables per environment/stage
- Using variable substitution in config files
- Avoiding secrets in code and YAML directly
- Rotating secrets and key vault usage
- Documenting variable and secret strategy
- Reviewing your pipeline for secret hygiene

</details>

<details>
<summary><strong>Day 20 – Service Connections & Security</strong></summary>

- Understanding service connections in Azure DevOps
- Connection types (Azure Resource Manager, GitHub, etc.)
- Least privilege for service connections
- Managing credentials and security tokens
- Approvals for using service connections
- Auditing who can create/modify connections
- Using managed identities where available (concept)
- Reviewing and cleaning up unneeded connections
- Documenting each service connection’s purpose
- Ensuring your pipelines use appropriate, secure connections

</details>

<details>
<summary><strong>Day 21 – Dashboards & Reporting</strong></summary>

- Creating dashboards in Azure DevOps
- Adding widgets for builds, releases, and work items
- Visualizing sprint progress and burndown
- Monitoring test results and code coverage
- Combining multiple project metrics on a dashboard
- Sharing dashboards with stakeholders
- Customizing dashboard layout and views
- Using analytics views (if available)
- Building at least one dashboard for your practice project
- Documenting how your team could use dashboards

</details>

<details>
<summary><strong>Day 22 – Integrations (GitHub, Other Tools)</strong></summary>

- Azure DevOps with GitHub repos (GitHub connection)
- Webhooks and service connections for external tools
- Integrating with issue trackers or chat tools (Teams)
- GitHub Actions vs Azure Pipelines high-level
- When to mix Azure DevOps and GitHub features
- Handling authentication across integrated systems
- Typical integration patterns in enterprises
- Documenting toolchain choices for your projects
- Experimenting with one integration (e.g. GitHub repo CI)
- Noting pros/cons of your chosen setup

</details>

<details>
<summary><strong>Day 23 – Infrastructure as Code & Azure DevOps</strong></summary>

- Basics of Infrastructure as Code (IaC)
- ARM/Bicep/Terraform high-level overview
- Storing IaC in Azure Repos
- Running IaC deployments from Pipelines
- Managing environment differences via IaC parameters
- CI/CD for infrastructure changes
- Approval flows for infra changes
- Drift detection and reconciliation (concept)
- Designing a simple IaC + app pipeline
- Planning small infra-related exercise

</details>

<details>
<summary><strong>Day 24 – Test Automation Integration</strong></summary>

- Unit tests vs integration vs end-to-end
- Integrating automated tests in CI pipeline
- Running UI/API tests in release pipelines
- Publishing test results and coverage to Azure DevOps
- Failing builds on insufficient coverage (optional)
- Tagging test runs to environments/releases
- Using Test Plans for manual test cases (if needed)
- Reporting quality metrics on dashboards
- Designing test stages in your pipeline
- Documenting testing strategy in README

</details>

<details>
<summary><strong>Day 25 – Realistic Scenario: Multi-Service Application</strong></summary>

- Designing CI/CD for a multi-service app (e.g. frontend + backend)
- Multiple repos vs monorepo considerations
- Coordinating builds and deployments
- Reusing templates across services
- Handling shared libraries/packages
- Managing environment variables across services
- Designing pipelines for each service
- Planning dependency order for deployments
- Documenting multi-service architecture & pipelines
- Starting a simple multi-service pipeline configuration

</details>

<details>
<summary><strong>Day 26 – Scenario Implementation: Repos & Branching</strong></summary>

- Setting up multiple repos or subfolders
- Defining branch strategy per service
- Aligning PR and branch policies across services
- Linking work items to changes across repos
- Simulating parallel feature development
- Handling cross-repo changes and coordination
- Documenting branching/governance in multi-service context
- Committing example service repos
- Testing PR workflows end-to-end
- Reviewing how comfortable you are with multi-repo work

</details>

<details>
<summary><strong>Day 27 – Scenario Implementation: Pipelines & Templates</strong></summary>

- Creating shared YAML templates for common steps
- Defining service-specific pipeline YAML files
- Using templates to reduce duplication
- Refactoring existing CI/CD definitions
- Scheduling builds for each service
- Deploying each service to the correct environment
- Testing multi-service deployment flow
- Monitoring logs and results for all services
- Documenting template and pipeline structure
- Committing finalized configuration

</details>

<details>
<summary><strong>Day 28 – Scenario Implementation: Policies, Security & Monitoring</strong></summary>

- Ensuring branch policies are in place for each repo
- Verifying PR build validations
- Checking service connections and secrets security
- Reviewing dashboards for multi-service view
- Setting alerts for failed builds/deployments
- Documenting SLAs and on-call responsibilities (concept)
- Running a simulated incident and recovery
- Validating logs and run histories for investigations
- Writing runbooks for common pipeline issues
- Finalizing scenario implementation and docs

</details>

<details>
<summary><strong>Day 29 – Review Core Azure DevOps Concepts</strong></summary>

- Re-capping Boards, Repos, Pipelines, Artifacts, Test Plans
- Reviewing CI/CD definitions from your projects
- Re-walking through branch and PR flows
- Revisiting variables, variable groups, and Key Vault
- Reviewing environments and approvals
- Checking understanding of service connections and security
- Updating personal Azure DevOps cheat sheet
- Listing strengths and weaknesses in your knowledge
- Planning targeted revision sessions
- Reflecting on how your DevOps mindset has evolved

</details>

<details>
<summary><strong>Day 30 – Additional Practice: New Small App Pipeline</strong></summary>

- Picking a new lightweight sample app (or library)
- Creating repo and minimal Boards usage
- Creating simple CI pipeline quickly from experience
- Adding basic CD to a test environment
- Integrating tests and code coverage (if relevant)
- Trying a slightly different pipeline approach
- Measuring time and effort vs your first attempts
- Documenting differences and improvements
- Saving as an extra portfolio example
- Pushing code and pipeline config to Azure DevOps

</details>

<details>
<summary><strong>Day 31 – DevOps Culture & Practices (Conceptual)</strong></summary>

- DevOps principles (collaboration, automation, measurement, sharing)
- CI vs CD vs continuous deployment definitions
- Shift-left testing and security concepts
- Feedback loops and observability
- Impact of DevOps on team culture
- Role of Azure DevOps in enabling DevOps practices
- Anti-patterns to avoid (silos, manual gates everywhere)
- Writing your own DevOps practice guide
- Reflecting on cultural changes you’d promote
- Identifying next steps to deepen DevOps understanding

</details>

<details>
<summary><strong>Day 32 – Code Quality, Security, & Compliance</strong></summary>

- Static analysis tools integration (e.g. SonarQube concept)
- Dependency scanning for vulnerabilities
- Secret scanning in repos
- License compliance for open-source dependencies
- Policy as code ideas (e.g. Azure Policy concept)
- Enforcing quality gates in pipelines
- Handling security findings and remediation
- Documenting security/compliance pipeline checks
- Planning future integration with security tools
- Reviewing your current pipelines from security perspective

</details>

<details>
<summary><strong>Day 33 – Documentation & Knowledge Sharing</strong></summary>

- Writing good project documentation
- README structure for repos
- Contributing guidelines for teams
- ADRs (Architecture Decision Records) concept
- Using Wikis in Azure DevOps
- Documenting pipeline changes and patterns
- Creating how-to documents for common workflows
- Encouraging documentation in PR process
- Setting up minimal wiki for your practice project
- Reviewing docs for clarity and completeness

</details>

<details>
<summary><strong>Day 34 – Interview & Scenario Practice</strong></summary>

- Practicing explanation of Azure DevOps services
- Walking through CI/CD setup for an example app
- Explaining branch policies and code review flows
- Describing how you’d improve an existing pipeline
- Answering scenario questions (e.g. broken build, rollback)
- Practicing with whiteboard diagrams
- Writing short written answers to common questions
- Identifying questions that reveal your strengths
- Identifying areas you need to revise more
- Adjusting your learning plan accordingly

</details>

<details>
<summary><strong>Day 35 – Portfolio: Cleaning & Polishing DevOps Projects</strong></summary>

- Ensuring Azure DevOps-related repos are tidy
- Documenting CI/CD pipelines clearly
- Including screenshots of pipeline runs and dashboards
- Highlighting key DevOps practices used
- Removing secrets and environment-specific details
- Adding “how to run” sections for others
- Cross-linking between related repos/projects
- Pinning relevant repos in GitHub or Azure DevOps
- Writing a short portfolio overview for DevOps work
- Reviewing everything from hiring manager perspective

</details>

<details>
<summary><strong>Day 36 – Portfolio: Case Studies & Stories</strong></summary>

- Writing a mini case study for your CI/CD project
- Framing problem, solution, and impact
- Describing trade-offs and design decisions
- Explaining how Azure DevOps supported your goals
- Including diagrams and pipeline samples
- Sharing case study as a markdown doc or blog draft
- Getting feedback from a peer/mentor (if possible)
- Iterating on clarity and depth of explanation
- Adding case study links to portfolio README
- Preparing to discuss case study in interviews

</details>

<details>
<summary><strong>Day 37 – Cross-Tool Perspective & Strategy</strong></summary>

- Comparing Azure DevOps with GitHub Actions, GitLab CI/CD, etc.
- When to choose Azure DevOps vs GitHub vs others
- Hybrid setups (e.g. GitHub repos + Azure Pipelines)
- Migration considerations between tools
- Vendor lock-in vs integration benefits
- Your personal preferences and experiences
- Updating your mental map of CI/CD ecosystem
- Documenting pros/cons of each platform you’ve used
- Deciding which tools to deepen next
- Reflecting on long-term DevOps tooling strategy

</details>

<details>
<summary><strong>Day 38 – Review & Weak Area Reinforcement</strong></summary>

- Reviewing all Azure DevOps notes and projects
- Identifying 2–3 weak areas (e.g. multi-stage YAML, Boards)
- Doing targeted small exercises to reinforce
- Re-running tricky pipelines and debugging issues
- Updating DevOps cheat sheet with new insights
- Ensuring your mental model of Azure DevOps is solid
- Preparing Q&A for yourself to self-test
- Logging outstanding questions for future study
- Reflecting on progress over 40 days
- Planning final touches for portfolio

</details>

<details>
<summary><strong>Day 39 – Communication & Storytelling</strong></summary>

- Explaining DevOps and Azure DevOps to non-technical stakeholders
- Highlighting benefits (faster delivery, quality, visibility)
- Avoiding jargon and focusing on outcomes
- Sharing real or hypothetical before/after scenarios
- Practicing 5–10 minute explanation of your setup
- Preparing visual aids (diagrams) if needed
- Asking for feedback on clarity from a peer
- Refining your narrative and examples
- Capturing final communication notes
- Feeling ready to discuss DevOps in interviews

</details>

<details>
<summary><strong>Day 40 – Final Review & Future Roadmap</strong></summary>

- Summarizing your Azure DevOps skills and experience
- Identifying advanced areas to focus on (e.g. complex CD patterns)
- Planning 3–6 month roadmap for DevOps growth
- Choosing certifications or deeper courses (if useful)
- Updating resume/LinkedIn with DevOps focus
- Sharing projects and case studies publicly
- Joining DevOps communities and meetups
- Setting ongoing practice and learning cadence
- Writing a final reflection on your 40-day DevOps journey
- Celebrating progress and planning your next DevOps milestone

</details>

