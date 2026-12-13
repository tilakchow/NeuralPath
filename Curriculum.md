# AGI Atlas

A reading-first curriculum across AI Engineering, AI Research, and Hardware & Chips.

# AI Engineering

## 1. Python & developer tools

- [ ] Python setup, virtual environments and uv
- [ ] Variables, data types and strings
- [ ] Lists, tuples, dictionaries and sets
- [ ] Conditions, loops and comprehensions
- [ ] Functions, arguments and scope
- [ ] Modules, classes and type hints
- [ ] Files, JSON, exceptions and debugging
- [ ] Iterators, generators and decorators
- [ ] pytest, fixtures and mocks
- [ ] Git branches, diffs and pull requests
- [ ] AI-assisted coding and code review

## 2. Data structures & algorithms

- [ ] Time and space complexity
- [ ] Arrays, strings and hash maps
- [ ] Stacks, queues and linked lists
- [ ] Sorting and binary search
- [ ] Two pointers and sliding windows
- [ ] Heaps and top-k results
- [ ] Trees and graph traversal
- [ ] Recursion and backtracking
- [ ] Greedy algorithms and dynamic programming

## 3. SQL & databases

- [ ] Tables, keys and constraints
- [ ] SELECT, WHERE and NULL
- [ ] Joins and relationships
- [ ] Grouping and aggregation
- [ ] CTEs and window functions
- [ ] Transactions, locks and isolation
- [ ] Indexes and query plans
- [ ] PostgreSQL connection pools
- [ ] Redis caching and expiration

## 4. Backend APIs & integrations

- [ ] HTTP methods and status codes
- [ ] FastAPI routing and request schemas
- [ ] Pydantic validation
- [ ] Sessions, JWT and OAuth
- [ ] Authentication and authorization
- [ ] Async I/O and cancellation
- [ ] Retries, timeouts and idempotency
- [ ] Streaming with SSE and WebSockets
- [ ] Webhooks, queues and workers
- [ ] ERP and support system integrations

## 5. Math for machine learning

- [ ] Functions, logarithms and exponents
- [ ] Vectors and matrices
- [ ] Dot products and cosine similarity
- [ ] NumPy shapes and broadcasting
- [ ] Probability and conditional probability
- [ ] Derivatives and gradients

## 6. Data preparation & feature engineering

- [ ] Features, labels and prediction time
- [ ] DataFrames and exploratory analysis
- [ ] Missing values, schema changes and deduplication
- [ ] Class imbalance and outliers
- [ ] Batch and streaming ingestion
- [ ] ETL, ELT and data contracts
- [ ] Scaling and categorical encoding
- [ ] Feature crosses and time windows
- [ ] Feature selection
- [ ] Training, validation and test sets
- [ ] Group and time-based splits
- [ ] Leakage prevention and point-in-time joins
- [ ] Feature stores and freshness
- [ ] Training-serving consistency

## 7. Machine learning fundamentals

- [ ] Supervised and unsupervised learning
- [ ] Linear and logistic regression
- [ ] Decision trees, forests and boosting
- [ ] Nearest neighbors and support vector machines
- [ ] Naive Bayes
- [ ] Classification thresholds and calibration
- [ ] Precision, recall, F1 and ROC curves
- [ ] MAE, MSE and R²
- [ ] Overfitting and regularization
- [ ] Cross-validation and hyperparameter tuning
- [ ] K-means and PCA

## 8. Deep learning & neural networks

- [ ] Weights, biases and activations
- [ ] Tensors and forward passes
- [ ] Loss functions
- [ ] Backpropagation and autograd
- [ ] Epochs, batches and optimizers
- [ ] PyTorch training loops
- [ ] Dropout and normalization
- [ ] Convolutional networks
- [ ] Recurrent networks and LSTMs
- [ ] Checkpoints and evaluation modes

## 9. Language models & LLM APIs

- [ ] Tokenization and subwords
- [ ] Embeddings
- [ ] Attention and transformer blocks
- [ ] Pretraining and instruction tuning
- [ ] Temperature, top-p and sampling
- [ ] Context limits and hallucinations
- [ ] Hosted APIs and local models
- [ ] Tokens, pricing and rate limits

## 10. Prompt engineering

- [ ] Instruction hierarchy
- [ ] Task descriptions and constraints
- [ ] Zero-shot and few-shot prompting
- [ ] Examples and counterexamples
- [ ] Task decomposition
- [ ] Clarification and abstention
- [ ] Response formatting
- [ ] Prompt versioning and regression tests

## 11. Context engineering

- [ ] Context windows and token budgets
- [ ] Relevance, freshness and trust
- [ ] Context ordering and lost-in-the-middle effects
- [ ] Just-in-time retrieval
- [ ] Tool output trimming
- [ ] Conversation compaction
- [ ] Context isolation
- [ ] Evidence coverage and context cost

## 12. Retrieval engineering & RAG

- [ ] Document parsing, OCR and metadata
- [ ] Chunk size, overlap and boundaries
- [ ] Choosing an embedding model and similarity metric for retrieval
- [ ] Exact search and HNSW
- [ ] pgvector and vector databases
- [ ] BM25 and hybrid retrieval
- [ ] Reciprocal rank fusion
- [ ] Cross-encoder reranking
- [ ] Query rewriting
- [ ] Non-Latin scripts and Romanization
- [ ] Code-switching and transliteration
- [ ] Source citations

## 13. Structured outputs & tool engineering

- [ ] JSON schemas and enums
- [ ] Structured response parsing
- [ ] Business-rule validation
- [ ] Tool descriptions and arguments
- [ ] Tool selection and execution
- [ ] Approvals for write actions
- [ ] Idempotency keys for write tools
- [ ] Pagination and bounded results
- [ ] Tool error contracts and when not to retry

## 14. Agent engineering & workflows

- [ ] Fixed workflows versus autonomous agents
- [ ] Prompt chains and routing
- [ ] Parallel tool execution
- [ ] Coordinator and worker patterns
- [ ] Evaluator and revision loops
- [ ] LangGraph nodes, edges and state
- [ ] Checkpoints and interrupts
- [ ] Single versus multi-agent designs

## 15. MCP, integrations & agent skills

- [ ] Hosts, clients and servers
- [ ] Tools, resources and prompts
- [ ] Capability discovery
- [ ] JSON-RPC and version negotiation
- [ ] stdio and Streamable HTTP
- [ ] Authorization and permission scopes
- [ ] Progress, cancellation and elicitation
- [ ] SDK compatibility and task handles
- [ ] SKILL.md and tool dependencies

## 16. Agent memory & state management

- [ ] Working context versus durable state
- [ ] Semantic, episodic and procedural memory
- [ ] Memory extraction and consolidation
- [ ] Provenance and conflicting facts
- [ ] Memory retrieval and ranking
- [ ] Thread and tenant boundaries
- [ ] Retention, corrections and deletion
- [ ] Memory quality evaluation

## 17. Harness engineering

- [ ] Model execution loops
- [ ] Workspace setup and repository instructions
- [ ] AGENTS.md and tool availability
- [ ] Permissions and sandbox boundaries
- [ ] Step, time and token limits
- [ ] Durable progress and crash recovery
- [ ] Handoffs and resumable tasks
- [ ] Automated tests and verification
- [ ] Failure replay and component ablation

## 18. Evaluation engineering

- [ ] Reference datasets and held-out cases
- [ ] Hit rate, Recall@k and Precision@k
- [ ] MRR and nDCG
- [ ] Correctness and faithfulness
- [ ] Citation support and false refusals
- [ ] Rule-based and human grading
- [ ] LLM judges and calibration
- [ ] Tool sequences and final outcomes
- [ ] pass@k versus pass^k
- [ ] Regression thresholds and uncertainty

## 19. Observability & LLM operations

- [ ] Logs, metrics, traces and spans
- [ ] Request IDs and model versions
- [ ] Prompt and tool traces
- [ ] Token counts and cost per task
- [ ] Latency percentiles
- [ ] Language-specific errors
- [ ] Feedback sampling and alerts
- [ ] OpenTelemetry and Langfuse

## 20. Fine-tuning & ML operations

- [ ] Prompting versus retrieval versus training
- [ ] Instruction data and label quality
- [ ] Full and parameter-efficient fine-tuning
- [ ] LoRA rank and scaling
- [ ] QLoRA and mixed precision
- [ ] Evaluation and catastrophic forgetting
- [ ] Experiment tracking and model registries
- [ ] Distribution drift and retraining

## 21. Inference engineering

- [ ] Prompt prefill and token decoding
- [ ] Hosted and self-hosted serving
- [ ] Weight and activation memory
- [ ] Time to first token and throughput
- [ ] Continuous batching
- [ ] Prefix and KV caching
- [ ] Quantization and speculative decoding
- [ ] Model routing and fallbacks
- [ ] Throughput under memory limits
- [ ] Quality versus cost benchmarks

## 22. Deployment & cloud engineering

- [ ] Linux processes and environment variables
- [ ] Docker images and containers
- [ ] Compose, ports and volumes
- [ ] CI/CD with GitHub Actions
- [ ] Cloud identity, storage and networking
- [ ] Managed AI endpoints
- [ ] Load testing and autoscaling
- [ ] Staged releases and rollback

## 23. AI security & reliability engineering

- [ ] Data and tool trust boundaries
- [ ] Prompt injection risks
- [ ] Authorization before retrieval
- [ ] Tenant-aware caching
- [ ] Personal data redaction
- [ ] Least privilege and secret management
- [ ] Dependency and MCP server review
- [ ] Sandbox and network isolation
- [ ] Circuit breakers and recovery

## 24. AI system design

- [ ] Product requirements and quality targets
- [ ] Traffic and capacity estimates
- [ ] API, retrieval and model architecture
- [ ] Queues and backpressure
- [ ] Partitioning and replication
- [ ] Consistency and cache invalidation
- [ ] Service objectives and incident response
- [ ] Multi-tenant RAG design
- [ ] Action-taking assistants and text-to-SQL

# AI Research

## 1. Proofs & discrete mathematics

- [ ] Sets and functions
- [ ] Propositions and quantifiers
- [ ] Necessary and sufficient conditions
- [ ] Direct proofs and contradiction
- [ ] Mathematical induction
- [ ] Counterexamples
- [ ] Counting and combinatorics
- [ ] Graph notation and asymptotic bounds

## 2. Linear algebra for research

- [ ] Vector spaces and bases
- [ ] Rank and null spaces
- [ ] Orthogonality and projections
- [ ] Least squares and QR decomposition
- [ ] Eigenvalues and eigenvectors
- [ ] Positive semidefinite matrices
- [ ] Singular value decomposition
- [ ] Low-rank approximation
- [ ] Condition numbers

## 3. Calculus & automatic differentiation

- [ ] Partial and directional derivatives
- [ ] Gradients and level sets
- [ ] Multivariable chain rule
- [ ] Jacobians and Hessians
- [ ] Taylor approximation
- [ ] Matrix derivatives
- [ ] Forward and reverse mode differentiation
- [ ] Finite difference gradient checks

## 4. Probability & random variables

- [ ] Conditional probability and Bayes’ rule
- [ ] Discrete and continuous distributions
- [ ] Joint and marginal distributions
- [ ] Expectation and variance
- [ ] Covariance and independence
- [ ] Conditional expectation
- [ ] Law of large numbers
- [ ] Central limit theorem
- [ ] Monte Carlo estimation

## 5. Statistical inference

- [ ] Population and sampling units
- [ ] Likelihood and maximum likelihood estimation
- [ ] Priors and posterior distributions
- [ ] Maximum a posteriori estimation
- [ ] Estimator bias and variance
- [ ] Standard errors and confidence intervals
- [ ] Bootstrap and permutation tests
- [ ] Hypothesis tests and statistical power
- [ ] Multiple comparisons

## 6. Information theory

- [ ] Surprisal and entropy
- [ ] Conditional entropy
- [ ] Cross-entropy loss
- [ ] KL divergence
- [ ] Mutual information
- [ ] Jensen’s inequality
- [ ] Coding length and compression
- [ ] Perplexity and tokenizer dependence

## 7. Optimization theory

- [ ] Convex sets and functions
- [ ] Smoothness and curvature
- [ ] First and second order optimality
- [ ] Gradient descent and step size
- [ ] Constrained optimization
- [ ] Lagrange multipliers
- [ ] Duality and KKT conditions
- [ ] Convergence and conditioning

## 8. Statistical learning theory

- [ ] Empirical and population risk
- [ ] Bias and variance
- [ ] Concentration inequalities
- [ ] Finite hypothesis classes
- [ ] PAC learning and sample complexity
- [ ] VC dimension
- [ ] Margins and kernel methods
- [ ] Regularization and generalization
- [ ] Distribution shift

## 9. Training dynamics

- [ ] Initialization and gradient flow
- [ ] Vanishing and exploding gradients
- [ ] Residual connections
- [ ] Batch and layer normalization
- [ ] Stochastic gradient noise
- [ ] Momentum, Adam and AdamW
- [ ] Learning-rate schedules
- [ ] Loss curves and instability

## 10. Representation learning

- [ ] Latent representations
- [ ] Autoencoders
- [ ] Self-supervised learning
- [ ] Contrastive losses
- [ ] Positive and hard negative pairs
- [ ] Collapse and shortcut learning
- [ ] Linear probes
- [ ] Transfer learning and domain adaptation

## 11. Vision & multimodal learning

- [ ] Patch embeddings
- [ ] Vision transformers
- [ ] Image and text encoders
- [ ] Contrastive image–text alignment
- [ ] Cross-attention and fusion
- [ ] Zero-shot classification
- [ ] Cross-modal retrieval

## 12. Probabilistic generative models

- [ ] Autoregressive factorization
- [ ] Explicit and implicit density models
- [ ] Latent variable models
- [ ] Variational inference
- [ ] Evidence lower bound
- [ ] Reparameterization trick
- [ ] Variational autoencoders
- [ ] Normalizing flows
- [ ] Adversarial objectives and mode collapse

## 13. Diffusion & flow matching

- [ ] Gaussian noise and forward diffusion
- [ ] Noise schedules
- [ ] Reverse denoising
- [ ] Score functions
- [ ] Noise prediction objectives
- [ ] Sampling and solver steps
- [ ] Classifier-free guidance
- [ ] Latent diffusion
- [ ] Conditional flow matching

## 14. Transformer architecture research

- [ ] Tokenization and sequence packing
- [ ] Self-attention and causal masks
- [ ] Multi-head and grouped-query attention
- [ ] Position encodings and RoPE
- [ ] Gated feed-forward layers
- [ ] Mixture-of-experts routing
- [ ] Long-context extrapolation

## 15. Language model pretraining

- [ ] Corpus composition and licensing
- [ ] Filtering and deduplication
- [ ] Contamination detection
- [ ] Causal and masked objectives
- [ ] Token and parameter budgets
- [ ] Compute-matched scaling laws
- [ ] Checkpoint selection
- [ ] Limits of small-scale extrapolation

## 16. Reinforcement learning

- [ ] Markov decision processes
- [ ] Discounted returns
- [ ] Value functions and Bellman equations
- [ ] Dynamic programming for MDPs
- [ ] Monte Carlo and temporal difference learning
- [ ] Q-learning and exploration
- [ ] Policy gradients and REINFORCE
- [ ] Actor-critic methods
- [ ] Proximal policy optimization

## 17. Post-training & alignment

- [ ] Supervised fine-tuning
- [ ] Preference pairs and reward models
- [ ] RLHF and KL regularization
- [ ] Direct preference optimization
- [ ] Verifiable rewards
- [ ] Test-time scaling and reasoning models
- [ ] Reward hacking and length bias
- [ ] Measuring alignment tax on benchmark suites

## 18. Interpretability & robustness

- [ ] Behavioral tests
- [ ] Feature visualization
- [ ] Attribution and saliency
- [ ] Mechanistic circuits
- [ ] Activation patching
- [ ] Causal interventions
- [ ] Spurious correlations
- [ ] Limits of explanations

## 19. Paper reading & prior work

- [ ] Research questions and claims
- [ ] Abstract and introduction
- [ ] Method assumptions and notation
- [ ] Figures and comparison tables
- [ ] Appendices and implementation details
- [ ] Backward and forward citations
- [ ] Related-work matrices

## 20. Reproduction & replication

- [ ] Reference implementations
- [ ] Dataset and model versions
- [ ] Random seeds and environment locks
- [ ] Exact reproduction versus conceptual replication
- [ ] Matched metrics
- [ ] Deviations from original settings
- [ ] Sensitivity analysis
- [ ] Discrepancy reports

## 21. Research questions & data design

- [ ] Novelty and closest published baseline
- [ ] Primary outcomes and controls
- [ ] Sampling frames and selection bias
- [ ] Annotation guidelines and blind review
- [ ] Inter-rater agreement
- [ ] Consent and data licenses
- [ ] Dataset documentation

## 22. Controlled experiments & analysis

- [ ] Predefined hypotheses and stopping rules
- [ ] Baseline strength and equal tuning budgets
- [ ] Ablation studies
- [ ] Factorial designs and interactions
- [ ] Paired tests and grouped bootstrap
- [ ] Seed variation versus sample variation
- [ ] Subgroup errors and negative findings
- [ ] Exploratory versus confirmatory analysis

## 23. Scientific writing, peer review & release

- [ ] Contribution statements
- [ ] Methods and reproducible details
- [ ] Figures with uncertainty
- [ ] Claims and limitations
- [ ] Compute and data disclosures
- [ ] Model cards
- [ ] Authorship and attribution
- [ ] Responsible release
- [ ] Venue selection
- [ ] Reviewer criteria
- [ ] Technical rebuttals
- [ ] Revision plans and rebuttal timelines
- [ ] Collaborator roles
- [ ] Research talks and oral defense
- [ ] Follow-up hypotheses
- [ ] Research agendas and stopping weak directions

# Hardware & Chips

## 1. Circuits, semiconductors & CMOS

- [ ] Voltage and current
- [ ] Resistance and Ohm’s law
- [ ] Series and parallel networks
- [ ] Kirchhoff’s laws
- [ ] Power and energy
- [ ] Capacitance and RC delay
- [ ] Signal levels and noise margins
- [ ] Conductors and insulators
- [ ] Semiconductors and doping
- [ ] PN junctions
- [ ] Diodes and transistors
- [ ] NMOS and PMOS switches
- [ ] CMOS inverter
- [ ] Dynamic power and leakage

## 2. Binary arithmetic & numerical formats

- [ ] Binary and hexadecimal conversion
- [ ] Signed and unsigned values
- [ ] Two’s complement
- [ ] Bitwise operators and shifts
- [ ] Fixed-point scaling
- [ ] Floating-point exponent and mantissa
- [ ] Rounding and overflow
- [ ] FP32, FP16, BF16 and INT8

## 3. Combinational logic

- [ ] Truth tables
- [ ] Boolean algebra and De Morgan’s laws
- [ ] NAND and NOR universality
- [ ] Karnaugh maps
- [ ] Multiplexers and decoders
- [ ] Comparators
- [ ] Half and full adders
- [ ] Arithmetic logic units

## 4. Sequential logic & timing

- [ ] Clocks and edges
- [ ] Latches and flip-flops
- [ ] Registers and counters
- [ ] Synchronous and asynchronous reset
- [ ] Setup and hold time
- [ ] Clock skew and metastability
- [ ] Finite state machines
- [ ] Clock-domain crossings and synchronizers

## 5. C and C++ for systems

- [ ] Types and integer widths
- [ ] Pointers and arrays
- [ ] Stack and heap
- [ ] Struct layout and alignment
- [ ] Dynamic memory and lifetime
- [ ] C++ references and ownership
- [ ] RAII and containers
- [ ] Compilation, linking and assembly

## 6. CPU architecture & RISC-V

- [ ] Instruction sets and microarchitecture
- [ ] Registers and program counter
- [ ] RISC-V instruction formats
- [ ] Addressing and load-store operations
- [ ] Branches and calling conventions
- [ ] Datapath and control
- [ ] Instruction pipeline
- [ ] Data hazards, forwarding and stalls
- [ ] Branch prediction

## 7. Memory hierarchy & operating systems

- [ ] Registers, SRAM, DRAM and storage
- [ ] Temporal and spatial locality
- [ ] Cache lines and mapping
- [ ] Associativity and eviction
- [ ] Write policies
- [ ] Virtual memory and page tables
- [ ] Translation lookaside buffers
- [ ] Page faults and memory allocation

## 8. Parallel architecture

- [ ] Processes and threads
- [ ] Shared memory and message passing
- [ ] Synchronization and atomics
- [ ] Race conditions and deadlocks
- [ ] Cache coherence and false sharing
- [ ] SIMD and vector instructions
- [ ] Task versus data parallelism
- [ ] Amdahl’s law

## 9. Performance measurement

- [ ] Wall time and device time
- [ ] Latency versus throughput
- [ ] Warmup and repeated timings
- [ ] Memory bandwidth
- [ ] Arithmetic intensity
- [ ] Roofline bounds
- [ ] Profiling counters
- [ ] Compute-bound and bandwidth-bound workloads

## 10. GPU architecture

- [ ] CPU and GPU execution models
- [ ] Streaming multiprocessors
- [ ] Threads, blocks and grids
- [ ] Warps and SIMT
- [ ] Warp scheduling
- [ ] Divergence
- [ ] Occupancy and register pressure
- [ ] Tensor cores

## 11. CUDA programming

- [ ] Host and device code
- [ ] Kernel launches
- [ ] Thread indexing and bounds
- [ ] Device allocation and transfers
- [ ] Block synchronization
- [ ] Reductions and atomics
- [ ] Streams and events
- [ ] Asynchronous error handling

## 12. GPU memory & kernel tuning

- [ ] Global and shared memory
- [ ] Coalesced accesses
- [ ] Bank conflicts
- [ ] Pinned memory and transfer overlap
- [ ] Numerical tolerances
- [ ] Nsight Compute metrics

## 13. Matrix multiplication & attention kernels

- [ ] Matrix storage order
- [ ] GEMM shapes and strides
- [ ] Thread-block tiling
- [ ] Operator fusion
- [ ] Stable and online softmax
- [ ] FlashAttention and memory traffic

## 14. Compilers & Triton

- [ ] Source code and intermediate representations
- [ ] Computation graphs
- [ ] Shape inference
- [ ] Lowering and code generation
- [ ] Triton program IDs
- [ ] Block pointers and masks
- [ ] Autotuning and specialization

## 15. Quantization & edge inference

- [ ] Symmetric and asymmetric quantization
- [ ] Scale and zero point
- [ ] Per-channel and per-tensor formats
- [ ] Post-training calibration
- [ ] Quantization-aware training
- [ ] Pruning and sparsity
- [ ] Knowledge distillation
- [ ] Operator support and latency on device

## 16. Distributed training systems

- [ ] Device interconnects and topology
- [ ] Collective communication
- [ ] All-reduce and reduce-scatter
- [ ] Data parallelism
- [ ] Tensor and pipeline parallelism
- [ ] Optimizer state sharding
- [ ] Gradient accumulation
- [ ] Communication overlap
- [ ] Checkpoint recovery

## 17. Verilog & SystemVerilog

- [ ] Modules and ports
- [ ] Vectors and signed arithmetic
- [ ] Continuous assignments
- [ ] Combinational and clocked blocks
- [ ] Blocking versus nonblocking assignments
- [ ] Parameters and generate constructs
- [ ] Synthesizable code
- [ ] Testbench basics

## 18. RTL design & interfaces

- [ ] Register-transfer level abstraction
- [ ] Datapath and controller separation
- [ ] Pipeline stages and valid bits
- [ ] Ready/valid handshakes
- [ ] Backpressure and stalls
- [ ] FIFOs and buffering
- [ ] Memory-mapped registers
- [ ] DMA and bus protocols

## 19. Design verification

- [ ] Verification plans
- [ ] Directed and randomized tests
- [ ] Python reference models
- [ ] Self-checking scoreboards and reference-model comparison
- [ ] Assertions and functional coverage
- [ ] Waveform debugging
- [ ] Formal properties and bounded proofs
- [ ] Reset and overflow corner cases

## 20. AI accelerator architecture

- [ ] Multiply-accumulate units
- [ ] Accumulator width and saturation
- [ ] Processing elements
- [ ] Systolic arrays
- [ ] Weight-stationary and output-stationary dataflows
- [ ] On-chip SRAM and data movement
- [ ] Array utilization
- [ ] Host integration

## 21. FPGA prototyping

- [ ] Lookup tables and flip-flops
- [ ] Block RAM and DSP slices
- [ ] FPGA technology mapping to LUTs
- [ ] Pin and I/O constraints (XDC)
- [ ] Place and route
- [ ] Bitstreams
- [ ] Resource utilization
- [ ] Board validation and debug

## 22. ASIC design & physical layout

- [ ] Process design kits and standard cells
- [ ] Logic synthesis and netlists
- [ ] Clock constraints
- [ ] Floorplanning and power grids
- [ ] Placement
- [ ] Clock tree synthesis
- [ ] Routing and congestion
- [ ] Parasitic extraction

## 23. Timing, signoff & hardware research

- [ ] Critical paths and slack
- [ ] Reading setup/hold slack reports in OpenSTA
- [ ] Process, voltage and temperature corners
- [ ] Design rule checking and layout versus schematic
- [ ] Power, performance and area
- [ ] Energy per operation
- [ ] Simulation versus physical measurements
- [ ] Matched workload benchmarking
- [ ] Hardware and model co-design
