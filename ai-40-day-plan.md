## 40-Day AI (General / Classical AI) Plan

Each day is an expandable section with 10 subtopics.

---

<details>
<summary><strong>Day 1 – What Is Artificial Intelligence?</strong></summary>

- Definitions of AI from different perspectives
- Weak AI vs strong AI concepts
- Symbolic vs statistical AI
- Historical milestones in AI
- Major application domains of AI
- AI vs ML vs DL recap
- Limitations of current AI systems
- Role of data and knowledge in AI
- Typical AI system pipeline
- Overview of topics for the next 40 days

</details>

<details>
<summary><strong>Day 2 – Intelligent Agents & Environments</strong></summary>

- Agent and environment definitions
- Percepts, actions, sensors, actuators
- Agent functions vs agent programs
- Types of agents (simple reflex, goal-based, utility-based)
- Performance measures and rationality
- PEAS (Performance, Environment, Actuators, Sensors)
- Environment properties (observable, deterministic, etc.)
- Examples of agent–environment setups
- Mapping to real-world AI systems
- Noting where ML agents fit into this framework

</details>

<details>
<summary><strong>Day 3 – Uninformed Search Strategies</strong></summary>

- Problem formulation in search terms
- States, actions, transition models
- Initial state and goal test
- Breadth-first search (BFS)
- Depth-first search (DFS)
- Uniform-cost search overview
- Completeness, optimality, time/space complexity
- Tree search vs graph search
- Simple coding or pseudocode for BFS/DFS
- Comparing uninformed search methods

</details>

<details>
<summary><strong>Day 4 – Informed Search & Heuristics</strong></summary>

- Concept of heuristics in search
- Best-first search idea
- Greedy best-first search
- A* search algorithm
- Admissible and consistent heuristics
- Designing heuristics for simple problems
- Trade-offs in heuristic design
- Practical examples (pathfinding, puzzles)
- Complexity considerations with A*
- Strengths and weaknesses of heuristic search

</details>

<details>
<summary><strong>Day 5 – Local Search & Optimization</strong></summary>

- Local search problem framing
- Hill-climbing algorithm
- Problem of local maxima and plateaus
- Simulated annealing concept
- Genetic algorithms high-level overview
- When local search is suitable
- Example: N-Queens with local search
- Representing states and neighbors
- Balancing exploration vs exploitation
- Real-world optimization scenarios

</details>

<details>
<summary><strong>Day 6 – Constraint Satisfaction Problems (CSPs)</strong></summary>

- What is a CSP
- Variables, domains, constraints
- Examples (Sudoku, map coloring)
- Backtracking search for CSPs
- Forward checking concept
- Arc consistency (AC-3) overview
- Variable and value ordering heuristics
- Differences from general search problems
- Encoding a simple CSP
- Where CSPs appear in real systems

</details>

<details>
<summary><strong>Day 7 – Propositional Logic</strong></summary>

- Syntax and semantics of propositional logic
- Logical connectives (AND, OR, NOT, etc.)
- Truth tables for simple formulas
- Logical equivalence and implication
- Validity and satisfiability concepts
- Horn clauses high-level
- Knowledge base as set of sentences
- Inference by enumeration idea
- Resolution conceptually
- Example of simple rule-based reasoning

</details>

<details>
<summary><strong>Day 8 – First-Order Logic (FOL)</strong></summary>

- Need for more expressive logic than propositional
- Predicates, functions, constants
- Quantifiers (∀, ∃)
- Translating statements to FOL
- Domain of discourse concept
- Differences between syntax and semantics
- Knowledge representation with FOL
- Expressing relations and properties
- Brief overview of FOL inference (high-level)
- Pros and cons of FOL for AI

</details>

<details>
<summary><strong>Day 9 – Knowledge Representation & Reasoning</strong></summary>

- Role of knowledge in AI
- Semantic networks basics
- Frames and frame-based representation
- Ontologies overview
- Description logics high-level
- Inference types (deduction, induction, abduction)
- Non-monotonic reasoning idea
- Closed-world vs open-world assumption
- Trade-offs between expressive power and efficiency
- Examples of knowledge-based systems

</details>

<details>
<summary><strong>Day 10 – Planning & State-Space Planning</strong></summary>

- Planning vs search distinction
- STRIPS-style representation basics
- Actions with preconditions and effects
- Forward vs backward planning
- Partial-order planning overview
- Planning as search in plan space
- Simple example of a planning problem
- Relationship between planning and CSPs
- Heuristics in planning
- Applications of automated planning

</details>

<details>
<summary><strong>Day 11 – Probabilistic Reasoning & Uncertainty</strong></summary>

- Need for handling uncertainty
- Basic probability recap
- Random variables and events
- Joint and conditional distributions
- Independence and conditional independence
- Bayes’ rule in AI context
- Noisy sensors and uncertain actions
- Probabilistic vs deterministic reasoning
- Trade-offs of probabilistic models
- Examples of probabilistic AI applications

</details>

<details>
<summary><strong>Day 12 – Bayesian Networks (Conceptual)</strong></summary>

- Directed graphical models idea
- Nodes as random variables
- Edges encoding conditional dependencies
- Factorization of joint distribution
- Conditional probability tables (CPTs)
- Simple example network (e.g. disease diagnosis)
- Inference queries (posterior probabilities)
- d-separation concept high-level
- Benefits of Bayesian networks
- Where Bayesian nets are used in practice

</details>

<details>
<summary><strong>Day 13 – Decision Theory & Utilities</strong></summary>

- Utility functions and preferences
- Expected utility calculation
- Decision networks influence diagrams
- Trade-offs between risk and reward
- Rational decision making under uncertainty
- Value of information concept
- Multi-attribute utility high-level
- Combining probabilities and utilities
- Example of decision-theoretic agent
- Connection to reinforcement learning policies

</details>

<details>
<summary><strong>Day 14 – Classical Machine Learning in AI Context</strong></summary>

- How ML fits into AI pipeline
- Supervised learning recap (classification/regression)
- Unsupervised learning recap (clustering)
- Reinforcement learning high-level
- Role of feature engineering
- Combining ML with symbolic reasoning (neuro-symbolic idea)
- Use of ML for perception modules
- Data-driven vs knowledge-driven AI comparison
- Examples of hybrid systems
- Planning which ML areas to deepen further

</details>

<details>
<summary><strong>Day 15 – Reinforcement Learning Basics</strong></summary>

- Agent–environment interaction loop
- States, actions, rewards
- Return and discount factor
- Policy, value function, Q-function
- Exploration vs exploitation dilemma
- Markov Decision Process (MDP) concept
- Reward design considerations
- Simple gridworld example
- High-level TD learning and Q-learning ideas
- RL use cases (games, control, robotics)

</details>

<details>
<summary><strong>Day 16 – Classical NLP (Pre-Deep Learning)</strong></summary>

- Text as data: tokens and documents
- Bag-of-words representation
- Term frequency (TF)
- Inverse document frequency (IDF)
- TF-IDF weighting
- N-grams concept
- Traditional NLP pipeline (tokenization, stemming)
- Simple text classification with classical ML
- Limitations of bag-of-words approaches
- Transition to word embeddings and modern NLP

</details>

<details>
<summary><strong>Day 17 – Classical Computer Vision</strong></summary>

- Images as pixel arrays
- Edge detection basics (Sobel, Canny overview)
- Filters and convolution idea (without deep nets)
- Feature descriptors (SIFT/SURF concept)
- Object detection/classification classical methods
- Template matching high-level
- Color spaces basics (RGB, HSV)
- Traditional CV pipelines vs deep learning CV
- Example: simple thresholding/contour detection
- Recognizing limits of classical CV approaches

</details>

<details>
<summary><strong>Day 18 – Expert Systems & Rule-Based AI</strong></summary>

- Definition of expert systems
- Knowledge base and inference engine
- Forward chaining vs backward chaining
- Rule syntax and firing
- Certainty factors concept
- Knowledge acquisition challenges
- Maintenance and brittleness issues
- Example domains (medical, troubleshooting)
- Comparison to modern data-driven systems
- Lessons learned from expert systems era

</details>

<details>
<summary><strong>Day 19 – Game Playing & Adversarial Search</strong></summary>

- Games as search problems
- Minimax algorithm concept
- Game trees and ply depth
- Alpha-beta pruning
- Evaluation functions for non-terminal states
- Perfect information vs partial information games
- Deterministic vs stochastic games
- Classic AI game systems (chess, checkers)
- Relationship to RL in games
- Modern game AI perspective

</details>

<details>
<summary><strong>Day 20 – Multi-Agent Systems (Intro)</strong></summary>

- Single-agent vs multi-agent environments
- Cooperative vs competitive agents
- Communication and coordination basics
- Emergent behavior concept
- Distributed problem solving
- Market-based approaches (high-level)
- Auctions and negotiation overview
- Swarm intelligence concept
- Examples (robot teams, simulations)
- Links to modern multi-agent RL research

</details>

<details>
<summary><strong>Day 21 – Robotics & Perception (High-Level)</strong></summary>

- Three main components: perception, planning, control
- Sensors and actuators basics
- Localization and mapping (SLAM high-level)
- Path planning in robotics
- Low-level vs high-level control
- Importance of real-world noise and uncertainty
- Safety considerations in robotics
- Use of ML for perception modules
- Use of classical planning for navigation
- Examples of real robotic systems

</details>

<details>
<summary><strong>Day 22 – Knowledge Graphs & Semantic Web</strong></summary>

- What is a knowledge graph
- Nodes, edges, and labeled relationships
- RDF triples (subject, predicate, object)
- SPARQL queries (high-level)
- Ontologies and vocabularies (OWL overview)
- Use cases (search, recommendations, QA)
- Relation to classical semantic networks
- Combining knowledge graphs with ML
- Industry examples (web-scale knowledge graphs)
- Future directions in knowledge graph research

</details>

<details>
<summary><strong>Day 23 – Reasoning Under Uncertainty (Advanced Concepts)</strong></summary>

- Probabilistic graphical models recap
- Markov networks overview
- Approximate inference methods (high-level)
- Sampling-based approaches (MCMC concept)
- Exact vs approximate trade-offs
- Decision-theoretic planning idea
- POMDPs (partially observable MDPs) concept
- Relationship to real-world sensor noise
- Examples of uncertain reasoning systems
- Noting areas for advanced specialized study

</details>

<details>
<summary><strong>Day 24 – Fuzzy Logic & Approximate Reasoning</strong></summary>

- Motivation for fuzzy logic (vague concepts)
- Fuzzy sets and membership functions
- Fuzzy rules and inference
- Defuzzification methods
- Example: fuzzy controller for simple system
- Comparison to probabilistic approaches
- Use cases in control and decision systems
- Limitations of fuzzy reasoning
- Hybrid fuzzy-neural systems idea
- Considering where fuzzy logic is appropriate

</details>

<details>
<summary><strong>Day 25 – AI Applications in Industry</strong></summary>

- AI in healthcare (diagnostics, triage)
- AI in finance (risk, trading, fraud)
- AI in retail (recommendations, demand forecasting)
- AI in manufacturing (predictive maintenance)
- AI in transportation (routing, autonomous driving)
- AI in customer service (chatbots, routing)
- Cross-industry patterns and differences
- Building vs buying AI solutions
- Integration with existing systems
- Ethical and regulatory constraints in real deployments

</details>

<details>
<summary><strong>Day 26 – Case Study: Search-Based Systems</strong></summary>

- Choosing a search-heavy problem (pathfinding, puzzle)
- Formalizing states, actions, goals
- Comparing BFS/DFS and A* on this problem
- Designing simple heuristics
- Measuring search performance
- Discussing optimality trade-offs
- Reflecting on heuristic quality
- Relating small example to big real-world search
- Documenting case study in notes
- Identifying lessons applicable to other domains

</details>

<details>
<summary><strong>Day 27 – Case Study: Recommender/Personalization Systems</strong></summary>

- Identifying user–item domain
- Outlining data sources needed
- Considering simple content-based approach
- Considering collaborative filtering idea
- Personalization vs general recommendations
- Handling cold-start users/items
- Feedback loops and bias amplification
- Online vs offline evaluation
- Business metrics (engagement, revenue, etc.)
- Ethical issues in personalization

</details>

<details>
<summary><strong>Day 28 – Case Study: Conversational Agents</strong></summary>

- Components of a chatbot/assistant
- NLU (intent/entity) concept
- Dialogue management basics
- Rule-based vs ML-based dialogue
- Response generation approaches
- Context and memory handling
- Evaluation of conversational systems
- Safety and guardrails
- Data collection and annotation challenges
- Alignment with user goals and expectations

</details>

<details>
<summary><strong>Day 29 – Case Study: Vision Systems</strong></summary>

- Defining a computer vision task (e.g. classification)
- Data collection and labeling issues
- Pre-deep learning approaches recap
- Deep learning CV (CNNs) overview
- Integration with other systems (e.g. robotics)
- Latency and hardware considerations
- Edge vs cloud processing
- Failure modes (occlusion, lighting, bias)
- Safety-critical CV applications
- Documenting this case study in your notes

</details>

<details>
<summary><strong>Day 30 – Tools & Languages for Classical AI</strong></summary>

- Overview of Prolog and logic programming
- Rule engines in modern stacks
- Knowledge representation libraries
- ML and DL frameworks (scikit-learn, PyTorch, etc.)
- Planning libraries and tools (high-level)
- Integrating symbolic tools with Python
- When to reach for specialized languages
- Interoperability with modern environments
- Learning resources for classic AI tools
- Deciding which tools to explore more deeply

</details>

<details>
<summary><strong>Day 31 – Reading: AI Textbook or Survey Chapters</strong></summary>

- Identifying a reputable AI textbook/survey
- Choosing 1–2 foundational chapters
- Skimming for big-picture structure
- Taking notes on key frameworks and definitions
- Mapping chapters to what you’ve learned so far
- Noting new concepts for follow-up study
- Trying end-of-chapter exercises (conceptual)
- Comparing textbook perspective to online tutorials
- Building a reference list for future
- Reflecting on historical vs modern emphases

</details>

<details>
<summary><strong>Day 32 – Mini Project: Rule-Based or Search-Based Agent</strong></summary>

- Choosing a simple domain (e.g. puzzle, game, advisor)
- Defining inputs, states, and outputs
- Implementing a basic rule engine or search procedure
- Encoding knowledge or rules clearly
- Handling simple user input or environment feedback
- Ensuring the agent reaches reasonable decisions
- Testing agent on multiple scenarios
- Documenting design and limitations
- Packaging code into a small project repo
- Listing ideas for version 2 (more intelligence)

</details>

<details>
<summary><strong>Day 33 – Mini Project: Enhancements & Hybrid Ideas</strong></summary>

- Identifying weaknesses in your project agent
- Considering where ML components could help
- Sketching hybrid symbolic–statistical improvements
- Adding simple probabilistic reasoning or scoring
- Expanding rule base or search capabilities
- Improving user interaction and explanations
- Running more test cases and logging outcomes
- Refining code structure for readability
- Updating documentation and README
- Reflecting on benefits and limitations of your approach

</details>

<details>
<summary><strong>Day 34 – Reflection: Classical vs Modern AI</strong></summary>

- Comparing symbolic methods to deep learning
- Where classical AI still shines
- Where data-driven methods dominate
- Interpreting industry trends (e.g. foundation models)
- Hybrid neuro-symbolic AI directions
- Long-term research questions in AI
- Personal interest areas within AI landscape
- Writing a brief comparison essay
- Updating your personal AI concept map
- Planning further reading on chosen subfields

</details>

<details>
<summary><strong>Day 35 – Ethics, Alignment & AI Safety</strong></summary>

- Short history of AI ethics and safety concerns
- Value alignment problem overview
- Misalignment examples and failure modes
- Short-term vs long-term AI risk perspectives
- Fairness, accountability, transparency recap
- Governance and regulation (high-level)
- Role of human oversight and control
- Personal principles for building AI responsibly
- Resources for deeper AI safety study
- Writing your own “AI ethics checklist”

</details>

<details>
<summary><strong>Day 36 – Human–AI Interaction & UX</strong></summary>

- Importance of UI/UX in AI systems
- Explaining AI outputs to users
- Handling uncertainty and confidence scores
- Building trust and avoiding overtrust
- Designing controls for user oversight
- Interactive vs batch AI experiences
- Feedback loops from users to improve AI
- Avoiding dark patterns in AI UX
- Evaluating human–AI systems with user tests
- Case studies of good/bad AI UX

</details>

<details>
<summary><strong>Day 37 – Review & Consolidation of Core Concepts</strong></summary>

- Listing all major AI topics covered
- Drawing a mind map of AI subfields
- Re-explaining key algorithms in simple terms
- Identifying 2–3 areas you understand best
- Identifying 2–3 areas needing more work
- Reviewing notes and highlighting essentials
- Creating flashcards or summaries
- Re-reading your mini project code and docs
- Updating your AI learning log
- Planning final portfolio and communication steps

</details>

<details>
<summary><strong>Day 38 – Portfolio & Documentation</strong></summary>

- Selecting AI mini project(s) to showcase
- Ensuring code is clean and commented
- Improving README with AI context and goals
- Adding architecture diagrams or flowcharts
- Explaining how AI techniques are applied
- Detailing limitations and next steps
- Adding references and further reading
- Pushing updated projects to GitHub
- Organizing projects into an AI portfolio section
- Checking repos from perspective of a reviewer

</details>

<details>
<summary><strong>Day 39 – Communication & Teaching Others</strong></summary>

- Preparing a short talk/slide deck on an AI topic
- Simplifying explanations for non-technical audience
- Using analogies responsibly
- Avoiding hype and exaggeration
- Writing a short blog post or note on AI concept
- Answering common beginner AI questions
- Sharing resources and learning paths with others
- Getting feedback on clarity of your explanations
- Updating your communication style accordingly
- Considering mentoring or study groups in future

</details>

<details>
<summary><strong>Day 40 – Final Review & AI Learning Roadmap</strong></summary>

- Summarizing your understanding of AI overall
- Clarifying your main interests (e.g. RL, planning, NLP)
- Designing a 3–6 month advanced AI learning plan
- Choosing textbooks, courses, or projects to pursue
- Updating resume/LinkedIn with AI focus
- Writing a reflection on your 40-day journey
- Identifying people/communities to follow
- Setting concrete practice and reading habits
- Committing to one deeper AI subfield next
- Celebrating completion and planning next milestone

</details>

