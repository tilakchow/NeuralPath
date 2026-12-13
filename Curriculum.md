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

### Reading & docs

- [Python · Official tutorial](https://docs.python.org/3/tutorial/)
- [Pro Git · Online book](https://git-scm.com/book/en/v2)
- [pytest · Getting started](https://docs.pytest.org/en/stable/getting-started.html)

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

### Reading & docs

- [Open Data Structures · Python edition](https://opendatastructures.org/ods-python/)
- [CP-Algorithms · Reference](https://cp-algorithms.com/)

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

### Reading & docs

- [PostgreSQL · Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [PostgreSQL · Window functions](https://www.postgresql.org/docs/current/tutorial-window.html)
- [Redis · Data types](https://redis.io/docs/latest/develop/data-types/)
- [SQLBolt · Interactive SQL lessons](https://sqlbolt.com/)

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

### Reading & docs

- [FastAPI · Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Python · asyncio](https://docs.python.org/3/library/asyncio.html)
- [Pydantic · Models](https://docs.pydantic.dev/latest/concepts/models/)

### See also

- [Eng 9 · Language models & LLM APIs](#roadmap/0/8)
- [Eng 13 · Structured outputs & tool engineering](#roadmap/0/12)
- [Eng 15 · MCP, integrations & agent skills](#roadmap/0/14)
- [Eng 23 · AI security & reliability engineering](#roadmap/0/22)

## 5. Math for machine learning

- [ ] Functions, logarithms and exponents
- [ ] Vectors and matrices
- [ ] Dot products and cosine similarity
- [ ] NumPy shapes and broadcasting
- [ ] Probability and conditional probability
- [ ] Derivatives and gradients

### Reading & docs

- [Dive into Deep Learning · Preliminaries](https://d2l.ai/chapter_preliminaries/index.html)
- [NumPy · Quickstart](https://numpy.org/doc/stable/user/quickstart.html)

### See also

- [Res 2 · Linear algebra for research](#roadmap/1/1)
- [Res 3 · Calculus & automatic differentiation](#roadmap/1/2)
- [Res 4 · Probability & random variables](#roadmap/1/3)
- [Res 7 · Optimization theory](#roadmap/1/6)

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

### Reading & docs

- [pandas · Introductory tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html)
- [scikit-learn · Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
- [Google · Production ML systems](https://developers.google.com/machine-learning/crash-course/production-ml-systems)
- [scikit-learn · Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html)

### See also

- [Res 20 · Reproduction & replication](#roadmap/1/19)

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

### Reading & docs

- [An Introduction to Statistical Learning · Free book](https://www.statlearning.com/)
- [scikit-learn · User guide](https://scikit-learn.org/stable/user_guide.html)

### See also

- [Res 8 · Statistical learning theory](#roadmap/1/7)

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

### Reading & docs

- [PyTorch · Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)
- [Dive into Deep Learning · Multilayer perceptrons](https://d2l.ai/chapter_multilayer-perceptrons/index.html)

### See also

- [Res 3 · Calculus & automatic differentiation](#roadmap/1/2)
- [Res 9 · Training dynamics](#roadmap/1/8)
- [Res 11 · Vision & multimodal learning](#roadmap/1/10)

## 9. Language models & LLM APIs

- [ ] Tokenization and subwords
- [ ] Embeddings
- [ ] Attention and transformer blocks
- [ ] Pretraining and instruction tuning
- [ ] Temperature, top-p and sampling
- [ ] Context limits and hallucinations
- [ ] Hosted APIs and local models
- [ ] Tokens, pricing and rate limits

### Reading & docs

- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Hugging Face · LLM course text](https://huggingface.co/learn/llm-course/chapter1/1)

### See also

- [Res 14 · Transformer architecture research](#roadmap/1/13)
- [Res 15 · Language model pretraining](#roadmap/1/14)
- [Eng 4 · Backend APIs & integrations](#roadmap/0/3)
- [Eng 21 · Inference engineering](#roadmap/0/20)

## 10. Prompt engineering

- [ ] Instruction hierarchy
- [ ] Task descriptions and constraints
- [ ] Zero-shot and few-shot prompting
- [ ] Examples and counterexamples
- [ ] Task decomposition
- [ ] Clarification and abstention
- [ ] Response formatting
- [ ] Prompt versioning and regression tests

### Reading & docs

- [OpenAI · Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)

## 11. Context engineering

- [ ] Context windows and token budgets
- [ ] Relevance, freshness and trust
- [ ] Context ordering and lost-in-the-middle effects
- [ ] Just-in-time retrieval
- [ ] Tool output trimming
- [ ] Conversation compaction
- [ ] Context isolation
- [ ] Evidence coverage and context cost

### Reading & docs

- [Anthropic · Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

### See also

- [Eng 16 · Agent memory & state management](#roadmap/0/15)
- [Eng 17 · Harness engineering](#roadmap/0/16)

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

### Reading & docs

- [Qdrant · Hybrid queries and RRF](https://qdrant.tech/documentation/concepts/hybrid-queries/)
- [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)
- [pgvector · Indexes and hybrid search](https://github.com/pgvector/pgvector)
- [IndicIRSuite](https://aclanthology.org/2024.acl-short.46/)
- [BEIR retrieval benchmark](https://arxiv.org/abs/2104.08663)

### See also

- [Eng 23 · AI security & reliability engineering](#roadmap/0/22)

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

### Reading & docs

- [OpenAI · Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [Anthropic · Writing tools for agents](https://www.anthropic.com/research/writing-tools-for-agents)

### See also

- [Eng 4 · Backend APIs & integrations](#roadmap/0/3)

## 14. Agent engineering & workflows

- [ ] Fixed workflows versus autonomous agents
- [ ] Prompt chains and routing
- [ ] Parallel tool execution
- [ ] Coordinator and worker patterns
- [ ] Evaluator and revision loops
- [ ] LangGraph nodes, edges and state
- [ ] Checkpoints and interrupts
- [ ] Single versus multi-agent designs

### Reading & docs

- [Anthropic · Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [LangGraph · Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)

### See also

- [Eng 17 · Harness engineering](#roadmap/0/16)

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

### Reading & docs

- [MCP · Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Python SDK · First steps](https://py.sdk.modelcontextprotocol.io/get-started/first-steps/)
- [Agent Skills · Specification](https://agentskills.io/specification)

### See also

- [Eng 4 · Backend APIs & integrations](#roadmap/0/3)

## 16. Agent memory & state management

- [ ] Working context versus durable state
- [ ] Semantic, episodic and procedural memory
- [ ] Memory extraction and consolidation
- [ ] Provenance and conflicting facts
- [ ] Memory retrieval and ranking
- [ ] Thread and tenant boundaries
- [ ] Retention, corrections and deletion
- [ ] Memory quality evaluation

### Reading & docs

- [LangChain · Memory overview](https://docs.langchain.com/oss/python/concepts/memory)
- [LangGraph · Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

### See also

- [Eng 11 · Context engineering](#roadmap/0/10)
- [Eng 19 · Observability & LLM operations](#roadmap/0/18)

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

### Reading & docs

- [OpenAI · Harness engineering](https://openai.com/index/harness-engineering/)
- [Anthropic · Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

### See also

- [Eng 11 · Context engineering](#roadmap/0/10)
- [Eng 14 · Agent engineering & workflows](#roadmap/0/13)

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

### Reading & docs

- [Anthropic · Agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Evidently AI · Ranking & retrieval metrics](https://www.evidentlyai.com/ranking-metrics/evaluating-recommender-systems)

### See also

- [Res 22 · Controlled experiments & analysis](#roadmap/1/21)

## 19. Observability & LLM operations

- [ ] Logs, metrics, traces and spans
- [ ] Request IDs and model versions
- [ ] Prompt and tool traces
- [ ] Token counts and cost per task
- [ ] Latency percentiles
- [ ] Language-specific errors
- [ ] Feedback sampling and alerts
- [ ] OpenTelemetry and Langfuse

### Reading & docs

- [OpenTelemetry · Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)
- [Google SRE · Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

### See also

- [Eng 23 · AI security & reliability engineering](#roadmap/0/22)
- [Eng 16 · Agent memory & state management](#roadmap/0/15)

## 20. Fine-tuning & ML operations

- [ ] Prompting versus retrieval versus training
- [ ] Instruction data and label quality
- [ ] Full and parameter-efficient fine-tuning
- [ ] LoRA rank and scaling
- [ ] QLoRA and mixed precision
- [ ] Evaluation and catastrophic forgetting
- [ ] Experiment tracking and model registries
- [ ] Distribution drift and retraining

### Reading & docs

- [Hugging Face · PEFT documentation](https://huggingface.co/docs/transformers/peft)
- [LoRA paper](https://arxiv.org/abs/2106.09685)
- [QLoRA paper](https://arxiv.org/abs/2305.14314)

### See also

- [Res 17 · Post-training & alignment](#roadmap/1/16)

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

### Reading & docs

- [vLLM · Optimization and tuning](https://docs.vllm.ai/en/stable/configuration/optimization/)
- [How to Scale Your Model · Inference](https://jax-ml.github.io/scaling-book/inference/)
- [PagedAttention paper](https://arxiv.org/abs/2309.06180)

### See also

- [Eng 9 · Language models & LLM APIs](#roadmap/0/8)
- [HW 15 · Quantization & edge inference](#roadmap/2/14)

## 22. Deployment & cloud engineering

- [ ] Linux processes and environment variables
- [ ] Docker images and containers
- [ ] Compose, ports and volumes
- [ ] CI/CD with GitHub Actions
- [ ] Cloud identity, storage and networking
- [ ] Managed AI endpoints
- [ ] Load testing and autoscaling
- [ ] Staged releases and rollback

### Reading & docs

- [Docker · Get started](https://docs.docker.com/get-started/)
- [GitHub Actions · Documentation](https://docs.github.com/en/actions)
- [AWS · Bedrock user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)

### See also

- [Eng 24 · AI system design](#roadmap/0/23)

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

### Reading & docs

- [OWASP · Generative AI risks](https://genai.owasp.org/llm-top-10/)
- [Google SRE · Handling overload](https://sre.google/sre-book/handling-overload/)

### See also

- [Eng 12 · Retrieval engineering & RAG](#roadmap/0/11)
- [Eng 19 · Observability & LLM operations](#roadmap/0/18)
- [Eng 4 · Backend APIs & integrations](#roadmap/0/3)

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

### Reading & docs

- [Google · Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml/)
- [Google SRE · Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [ML Test Score paper](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/)

### See also

- [Eng 22 · Deployment & cloud engineering](#roadmap/0/21)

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

### Reading & docs

- [MIT · Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf)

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

### Reading & docs

- [Mathematics for Machine Learning · Ch. 2–4 & 10 (Ch. 5→Res 3, Ch. 6→Res 5, Ch. 7→Res 7)](https://mml-book.github.io/)

### See also

- [Eng 5 · Math for machine learning](#roadmap/0/4)
- [Res 3 · Calculus & automatic differentiation (MML Ch. 5 vector calculus)](#roadmap/1/2)
- [Res 5 · Statistical inference (MML Ch. 6 probability)](#roadmap/1/4)
- [Res 7 · Optimization theory (MML Ch. 7 continuous optimization)](#roadmap/1/6)

## 3. Calculus & automatic differentiation

- [ ] Partial and directional derivatives
- [ ] Gradients and level sets
- [ ] Multivariable chain rule
- [ ] Jacobians and Hessians
- [ ] Taylor approximation
- [ ] Matrix derivatives
- [ ] Forward and reverse mode differentiation
- [ ] Finite difference gradient checks

### Reading & docs

- [PyTorch · Autograd mechanics](https://docs.pytorch.org/docs/stable/notes/autograd.html)

### See also

- [Eng 5 · Math for machine learning](#roadmap/0/4)
- [Eng 8 · Deep learning & neural networks](#roadmap/0/7)
- [Res 2 · Linear algebra for research (MML Ch. 5 vector calculus)](#roadmap/1/1)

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

### Reading & docs

- [Introduction to Probability · Online textbook](https://probabilitycourse.com/)

### See also

- [Eng 5 · Math for machine learning](#roadmap/0/4)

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

### Reading & docs

- [OpenIntro Statistics · Free textbook](https://www.openintro.org/book/os/)

### See also

- [Res 22 · Controlled experiments & analysis](#roadmap/1/21)
- [Res 2 · Linear algebra for research (MML Ch. 6 probability & models)](#roadmap/1/1)

## 6. Information theory

- [ ] Surprisal and entropy
- [ ] Conditional entropy
- [ ] Cross-entropy loss
- [ ] KL divergence
- [ ] Mutual information
- [ ] Jensen’s inequality
- [ ] Coding length and compression
- [ ] Perplexity and tokenizer dependence

### Reading & docs

- [Dive into Deep Learning · Information theory](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html)

### See also

- [Res 15 · Language model pretraining](#roadmap/1/14)

## 7. Optimization theory

- [ ] Convex sets and functions
- [ ] Smoothness and curvature
- [ ] First and second order optimality
- [ ] Gradient descent and step size
- [ ] Constrained optimization
- [ ] Lagrange multipliers
- [ ] Duality and KKT conditions
- [ ] Convergence and conditioning

### Reading & docs

- [Boyd and Vandenberghe · Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/)

### See also

- [Eng 5 · Math for machine learning](#roadmap/0/4)
- [Res 2 · Linear algebra for research (MML Ch. 7 continuous optimization)](#roadmap/1/1)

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

### Reading & docs

- [Stanford CS229 · Learning theory notes](https://cs229.stanford.edu/notes2019fall/cs229-notes4.pdf)
- [Foundations of Machine Learning · Course text](https://cs.nyu.edu/~mohri/mlbook/)

### See also

- [Eng 7 · Machine learning fundamentals](#roadmap/0/6)

## 9. Training dynamics

- [ ] Initialization and gradient flow
- [ ] Vanishing and exploding gradients
- [ ] Residual connections
- [ ] Batch and layer normalization
- [ ] Stochastic gradient noise
- [ ] Momentum, Adam and AdamW
- [ ] Learning-rate schedules
- [ ] Loss curves and instability

### Reading & docs

- [Deep Learning · Optimization for training](https://www.deeplearningbook.org/contents/optimization.html)
- [Adam · Original paper](https://arxiv.org/abs/1412.6980)
- [Decoupled Weight Decay Regularization](https://arxiv.org/abs/1711.05101)
- [Deep Residual Learning](https://arxiv.org/abs/1512.03385)

### See also

- [Eng 8 · Deep learning & neural networks](#roadmap/0/7)

## 10. Representation learning

- [ ] Latent representations
- [ ] Autoencoders
- [ ] Self-supervised learning
- [ ] Contrastive losses
- [ ] Positive and hard negative pairs
- [ ] Collapse and shortcut learning
- [ ] Linear probes
- [ ] Transfer learning and domain adaptation

### Reading & docs

- [Deep Learning · Representation learning](https://www.deeplearningbook.org/contents/representation.html)
- [SimCLR · Contrastive learning](https://arxiv.org/abs/2002.05709)

### See also

- [Res 18 · Interpretability & robustness](#roadmap/1/17)

## 11. Vision & multimodal learning

- [ ] Patch embeddings
- [ ] Vision transformers
- [ ] Image and text encoders
- [ ] Contrastive image–text alignment
- [ ] Cross-attention and fusion
- [ ] Zero-shot classification
- [ ] Cross-modal retrieval

### Reading & docs

- [Vision Transformer](https://arxiv.org/abs/2010.11929)
- [CLIP](https://arxiv.org/abs/2103.00020)

### See also

- [Eng 8 · Deep learning & neural networks](#roadmap/0/7)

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

### Reading & docs

- [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114)
- [Generative Adversarial Nets](https://arxiv.org/abs/1406.2661)
- [Normalizing flows review](https://arxiv.org/abs/1912.02762)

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

### Reading & docs

- [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239)
- [Latent diffusion](https://arxiv.org/abs/2112.10752)
- [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747)

## 14. Transformer architecture research

- [ ] Tokenization and sequence packing
- [ ] Self-attention and causal masks
- [ ] Multi-head and grouped-query attention
- [ ] Position encodings and RoPE
- [ ] Gated feed-forward layers
- [ ] Mixture-of-experts routing
- [ ] Long-context extrapolation

### Reading & docs

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Grouped-query attention](https://arxiv.org/abs/2305.13245)
- [Switch Transformers](https://arxiv.org/abs/2101.03961)

### See also

- [Eng 9 · Language models & LLM APIs](#roadmap/0/8)

## 15. Language model pretraining

- [ ] Corpus composition and licensing
- [ ] Filtering and deduplication
- [ ] Contamination detection
- [ ] Causal and masked objectives
- [ ] Token and parameter budgets
- [ ] Compute-matched scaling laws
- [ ] Checkpoint selection
- [ ] Limits of small-scale extrapolation

### Reading & docs

- [Stanford CS336 · Language modeling from scratch](https://cs336.stanford.edu/)
- [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556)
- [The FineWeb datasets](https://arxiv.org/abs/2406.17557)
- [Llama 2 technical report](https://arxiv.org/abs/2307.09288)

### See also

- [Eng 9 · Language models & LLM APIs](#roadmap/0/8)
- [Res 6 · Information theory](#roadmap/1/5)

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

### Reading & docs

- [Spinning Up · Key concepts](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)
- [Policy optimization](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html)
- [PPO paper](https://arxiv.org/abs/1707.06347)

## 17. Post-training & alignment

- [ ] Supervised fine-tuning
- [ ] Preference pairs and reward models
- [ ] RLHF and KL regularization
- [ ] Direct preference optimization
- [ ] Verifiable rewards
- [ ] Test-time scaling and reasoning models
- [ ] Reward hacking and length bias
- [ ] Measuring alignment tax on benchmark suites

### Reading & docs

- [InstructGPT](https://arxiv.org/abs/2203.02155)
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
- [DeepSeek-R1 · Reasoning via RL](https://arxiv.org/abs/2501.12948)

### See also

- [Eng 20 · Fine-tuning & ML operations](#roadmap/0/19)

## 18. Interpretability & robustness

- [ ] Behavioral tests
- [ ] Feature visualization
- [ ] Attribution and saliency
- [ ] Mechanistic circuits
- [ ] Activation patching
- [ ] Causal interventions
- [ ] Spurious correlations
- [ ] Limits of explanations

### Reading & docs

- [Distill · An introduction to circuits](https://distill.pub/2020/circuits/zoom-in/)
- [Causal tracing in language models](https://arxiv.org/abs/2202.05262)
- [The Mythos of Model Interpretability](https://arxiv.org/abs/1606.03490)

### See also

- [Res 10 · Representation learning](#roadmap/1/9)

## 19. Paper reading & prior work

- [ ] Research questions and claims
- [ ] Abstract and introduction
- [ ] Method assumptions and notation
- [ ] Figures and comparison tables
- [ ] Appendices and implementation details
- [ ] Backward and forward citations
- [ ] Related-work matrices

### Reading & docs

- [Keshav · How to Read a Paper](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf)

### See also

- [Res 23 · Scientific writing, peer review & release](#roadmap/1/22)

## 20. Reproduction & replication

- [ ] Reference implementations
- [ ] Dataset and model versions
- [ ] Random seeds and environment locks
- [ ] Exact reproduction versus conceptual replication
- [ ] Matched metrics
- [ ] Deviations from original settings
- [ ] Sensitivity analysis
- [ ] Discrepancy reports

### Reading & docs

- [JMLR · Improving reproducibility](https://jmlr.org/papers/v22/20-303.html)

### See also

- [Eng 6 · Data preparation & feature engineering](#roadmap/0/5)

## 21. Research questions & data design

- [ ] Novelty and closest published baseline
- [ ] Primary outcomes and controls
- [ ] Sampling frames and selection bias
- [ ] Annotation guidelines and blind review
- [ ] Inter-rater agreement
- [ ] Consent and data licenses
- [ ] Dataset documentation

### Reading & docs

- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010)

### See also

- [Res 22 · Controlled experiments & analysis](#roadmap/1/21)

## 22. Controlled experiments & analysis

- [ ] Predefined hypotheses and stopping rules
- [ ] Baseline strength and equal tuning budgets
- [ ] Ablation studies
- [ ] Factorial designs and interactions
- [ ] Paired tests and grouped bootstrap
- [ ] Seed variation versus sample variation
- [ ] Subgroup errors and negative findings
- [ ] Exploratory versus confirmatory analysis

### Reading & docs

- [ACL · Statistical significance testing in NLP](https://aclanthology.org/P18-1128/)

### See also

- [Eng 18 · Evaluation engineering](#roadmap/0/17)
- [Res 21 · Research questions & data design](#roadmap/1/20)
- [Res 5 · Statistical inference](#roadmap/1/4)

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

### Reading & docs

- [Model Cards for Model Reporting](https://research.google/pubs/model-cards-for-model-reporting/)
- [NeurIPS · Paper checklist](https://neurips.cc/public/guides/PaperChecklist)
- [NeurIPS · Reviewer guidelines](https://neurips.cc/Conferences/2025/ReviewerGuidelines)

### See also

- [Res 19 · Paper reading & prior work](#roadmap/1/18)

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

### Reading & docs

- [Lessons in Electric Circuits · Direct current](https://www.ibiblio.org/kuphaldt/electricCircuits/DC/index.html)
- [Lessons in Electric Circuits · Semiconductors](https://www.ibiblio.org/kuphaldt/electricCircuits/Semi/index.html)
- [CMOS gate circuits](https://www.ibiblio.org/kuphaldt/electricCircuits/Digital/DIGI_3.html)

## 2. Binary arithmetic & numerical formats

- [ ] Binary and hexadecimal conversion
- [ ] Signed and unsigned values
- [ ] Two’s complement
- [ ] Bitwise operators and shifts
- [ ] Fixed-point scaling
- [ ] Floating-point exponent and mantissa
- [ ] Rounding and overflow
- [ ] FP32, FP16, BF16 and INT8

### Reading & docs

- [Berkeley CS61C · Number representation](https://notes.cs61c.org/content/number-rep)
- [NVIDIA · Floating point and IEEE 754](https://docs.nvidia.com/cuda/floating-point/index.html)

## 3. Combinational logic

- [ ] Truth tables
- [ ] Boolean algebra and De Morgan’s laws
- [ ] NAND and NOR universality
- [ ] Karnaugh maps
- [ ] Multiplexers and decoders
- [ ] Comparators
- [ ] Half and full adders
- [ ] Arithmetic logic units

### Reading & docs

- [Lessons in Electric Circuits · Combinational logic](https://www.ibiblio.org/kuphaldt/electricCircuits/Digital/DIGI_9.html)
- [Berkeley CS61C · Combinational logic](https://notes.cs61c.org/content/sds-combinational-logic)

## 4. Sequential logic & timing

- [ ] Clocks and edges
- [ ] Latches and flip-flops
- [ ] Registers and counters
- [ ] Synchronous and asynchronous reset
- [ ] Setup and hold time
- [ ] Clock skew and metastability
- [ ] Finite state machines
- [ ] Clock-domain crossings and synchronizers

### Reading & docs

- [Lessons in Electric Circuits · Multivibrators and flip-flops](https://www.ibiblio.org/kuphaldt/electricCircuits/Digital/DIGI_10.html)
- [Berkeley CS61C · Synchronous digital systems & state](https://notes.cs61c.org/content/sds-state)

## 5. C and C++ for systems

- [ ] Types and integer widths
- [ ] Pointers and arrays
- [ ] Stack and heap
- [ ] Struct layout and alignment
- [ ] Dynamic memory and lifetime
- [ ] C++ references and ownership
- [ ] RAII and containers
- [ ] Compilation, linking and assembly

### Reading & docs

- [Beej’s Guide to C](https://beej.us/guide/bgc/html/split/)
- [Learn C++ · Written tutorials](https://www.learncpp.com/)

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

### Reading & docs

- [Berkeley CS61C · CPU datapath & RISC-V](https://notes.cs61c.org/content/datapath/)
- [RISC-V · RV32I specification](https://docs.riscv.org/reference/isa/unpriv/rv32.html)

## 7. Memory hierarchy & operating systems

- [ ] Registers, SRAM, DRAM and storage
- [ ] Temporal and spatial locality
- [ ] Cache lines and mapping
- [ ] Associativity and eviction
- [ ] Write policies
- [ ] Virtual memory and page tables
- [ ] Translation lookaside buffers
- [ ] Page faults and memory allocation

### Reading & docs

- [Berkeley · Direct-mapped caches](https://notes.cs61c.org/content/caches-ii/direct-mapped/)
- [OSTEP · Virtual memory and paging](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf)

## 8. Parallel architecture

- [ ] Processes and threads
- [ ] Shared memory and message passing
- [ ] Synchronization and atomics
- [ ] Race conditions and deadlocks
- [ ] Cache coherence and false sharing
- [ ] SIMD and vector instructions
- [ ] Task versus data parallelism
- [ ] Amdahl’s law

### Reading & docs

- [OSTEP · Concurrency and threads](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)
- [Berkeley CS61C · Parallelism (MIMD/TLP)](https://notes.cs61c.org/content/parallel-tlp)

## 9. Performance measurement

- [ ] Wall time and device time
- [ ] Latency versus throughput
- [ ] Warmup and repeated timings
- [ ] Memory bandwidth
- [ ] Arithmetic intensity
- [ ] Roofline bounds
- [ ] Profiling counters
- [ ] Compute-bound and bandwidth-bound workloads

### Reading & docs

- [How to Scale Your Model · Rooflines](https://jax-ml.github.io/scaling-book/roofline/)
- [MLSys · Performance equations](https://mlsysbook.ai/mlsysim/math.html)

## 10. GPU architecture

- [ ] CPU and GPU execution models
- [ ] Streaming multiprocessors
- [ ] Threads, blocks and grids
- [ ] Warps and SIMT
- [ ] Warp scheduling
- [ ] Divergence
- [ ] Occupancy and register pressure
- [ ] Tensor cores

### Reading & docs

- [GPU performance background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html)

### See also

- [HW 12 · GPU memory & kernel tuning](#roadmap/2/11)

## 11. CUDA programming

- [ ] Host and device code
- [ ] Kernel launches
- [ ] Thread indexing and bounds
- [ ] Device allocation and transfers
- [ ] Block synchronization
- [ ] Reductions and atomics
- [ ] Streams and events
- [ ] Asynchronous error handling

### Reading & docs

- [NVIDIA · CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)

## 12. GPU memory & kernel tuning

- [ ] Global and shared memory
- [ ] Coalesced accesses
- [ ] Bank conflicts
- [ ] Pinned memory and transfer overlap
- [ ] Numerical tolerances
- [ ] Nsight Compute metrics

### Reading & docs

- [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [Nsight Compute · Profiling guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)

### See also

- [HW 10 · GPU architecture](#roadmap/2/9)
- [HW 13 · Matrix multiplication & attention kernels](#roadmap/2/12)
- [HW 14 · Compilers & Triton](#roadmap/2/13)

## 13. Matrix multiplication & attention kernels

- [ ] Matrix storage order
- [ ] GEMM shapes and strides
- [ ] Thread-block tiling
- [ ] Operator fusion
- [ ] Stable and online softmax
- [ ] FlashAttention and memory traffic

### Reading & docs

- [NVIDIA · Matrix multiplication guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html)
- [FlashAttention paper](https://arxiv.org/abs/2205.14135)

### See also

- [HW 12 · GPU memory & kernel tuning](#roadmap/2/11)
- [HW 20 · AI accelerator architecture](#roadmap/2/19)

## 14. Compilers & Triton

- [ ] Source code and intermediate representations
- [ ] Computation graphs
- [ ] Shape inference
- [ ] Lowering and code generation
- [ ] Triton program IDs
- [ ] Block pointers and masks
- [ ] Autotuning and specialization

### Reading & docs

- [Triton · Written tutorials](https://triton-lang.org/main/getting-started/tutorials/)
- [LLVM · MLIR Toy tutorial](https://mlir.llvm.org/docs/Tutorials/Toy/)

### See also

- [HW 12 · GPU memory & kernel tuning](#roadmap/2/11)

## 15. Quantization & edge inference

- [ ] Symmetric and asymmetric quantization
- [ ] Scale and zero point
- [ ] Per-channel and per-tensor formats
- [ ] Post-training calibration
- [ ] Quantization-aware training
- [ ] Pruning and sparsity
- [ ] Knowledge distillation
- [ ] Operator support and latency on device

### Reading & docs

- [ONNX Runtime · Model quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)
- [TensorRT documentation](https://docs.nvidia.com/deeplearning/tensorrt/latest/)

### See also

- [Eng 21 · Inference engineering](#roadmap/0/20)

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

### Reading & docs

- [PyTorch · Distributed communication](https://docs.pytorch.org/docs/stable/distributed.html)
- [NCCL user guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/)
- [ZeRO paper](https://arxiv.org/abs/1910.02054)

## 17. Verilog & SystemVerilog

- [ ] Modules and ports
- [ ] Vectors and signed arithmetic
- [ ] Continuous assignments
- [ ] Combinational and clocked blocks
- [ ] Blocking versus nonblocking assignments
- [ ] Parameters and generate constructs
- [ ] Synthesizable code
- [ ] Testbench basics

### Reading & docs

- [ChipVerify · Verilog tutorial](https://www.chipverify.com/verilog/verilog-tutorial)
- [HDLBits · Verilog reference problems](https://hdlbits.01xz.net/wiki/Problem_sets)

## 18. RTL design & interfaces

- [ ] Register-transfer level abstraction
- [ ] Datapath and controller separation
- [ ] Pipeline stages and valid bits
- [ ] Ready/valid handshakes
- [ ] Backpressure and stalls
- [ ] FIFOs and buffering
- [ ] Memory-mapped registers
- [ ] DMA and bus protocols

### Reading & docs

- [Ready/valid interface design](https://fpgacpu.ca/fpga/handshake.html)

## 19. Design verification

- [ ] Verification plans
- [ ] Directed and randomized tests
- [ ] Python reference models
- [ ] Self-checking scoreboards and reference-model comparison
- [ ] Assertions and functional coverage
- [ ] Waveform debugging
- [ ] Formal properties and bounded proofs
- [ ] Reset and overflow corner cases

### Reading & docs

- [cocotb documentation](https://docs.cocotb.org/en/stable/)
- [Verilator · User’s guide](https://www.veripool.org/guide/latest/)
- [SymbiYosys · Formal verification](https://symbiyosys.readthedocs.io/en/latest/)

## 20. AI accelerator architecture

- [ ] Multiply-accumulate units
- [ ] Accumulator width and saturation
- [ ] Processing elements
- [ ] Systolic arrays
- [ ] Weight-stationary and output-stationary dataflows
- [ ] On-chip SRAM and data movement
- [ ] Array utilization
- [ ] Host integration

### Reading & docs

- [In-datacenter TPU analysis](https://arxiv.org/abs/1704.04760)
- [MIT · Hardware accelerators for DNNs](https://eyeriss.mit.edu/tutorial.html)
- [Gemmini architecture and software](https://github.com/ucb-bar/gemmini)

### See also

- [HW 13 · Matrix multiplication & attention kernels](#roadmap/2/12)

## 21. FPGA prototyping

- [ ] Lookup tables and flip-flops
- [ ] Block RAM and DSP slices
- [ ] FPGA technology mapping to LUTs
- [ ] Pin and I/O constraints (XDC)
- [ ] Place and route
- [ ] Bitstreams
- [ ] Resource utilization
- [ ] Board validation and debug

### Reading & docs

- [AMD · Vivado synthesis guide](https://docs.amd.com/r/en-US/ug901-vivado-synthesis)
- [Yosys · FPGA synthesis](https://yosyshq.readthedocs.io/projects/yosys/en/latest/)

## 22. ASIC design & physical layout

- [ ] Process design kits and standard cells
- [ ] Logic synthesis and netlists
- [ ] Clock constraints
- [ ] Floorplanning and power grids
- [ ] Placement
- [ ] Clock tree synthesis
- [ ] Routing and congestion
- [ ] Parasitic extraction

### Reading & docs

- [OpenROAD · RTL to GDSII flow](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html)
- [SkyWater SKY130 PDK documentation](https://skywater-pdk.readthedocs.io/en/main/)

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

### Reading & docs

- [OpenSTA · Static timing analysis](https://github.com/The-OpenROAD-Project/OpenSTA)
- [MLPerf Inference · Benchmark documentation](https://docs.mlcommons.org/inference/)
