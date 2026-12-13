# NeuralPath

A reading-first curriculum across AI Engineering, AI Research, and Hardware & Chips.

# AI Engineering

## 1. Python & developer tools

Write a JSON reader and test what happens when a key is missing.

- [Python · Official tutorial](https://docs.python.org/3/tutorial/) — Ch. 3–9 · Python basics through classes, then Ch. 12 on virtual environments
- [Pro Git · Online book](https://git-scm.com/book/en/v2) — Pro Git · Ch. 2–3, from commits to merging
- [pytest · Getting started](https://docs.pytest.org/en/stable/getting-started.html) — pytest · First test through grouping tests

- [Watch · Learn Python – Interactive Course 2026](https://www.youtube.com/watch?v=kLZgQWjnUz0)

## 2. Data structures & algorithms

Find the top k terms in a file. Explain your memory cost.

- [Open Data Structures](https://opendatastructures.org/ods-python/) — Ch. 1–3, 5 and 10–12 · Lists, hash tables, heaps, sorting and graphs
- [CP-Algorithms · Binary search](https://cp-algorithms.com/num_methods/binary_search.html) — Search in sorted arrays → Search on arbitrary predicate

- [Watch · Learn Data Structures and Algorithms in Python with Visualizations](https://www.youtube.com/watch?v=ybe6EGe_wjo)

## 3. SQL & databases

Fetch the latest event per user and resolve timestamp ties.

- [PostgreSQL · Tutorial](https://www.postgresql.org/docs/current/tutorial.html) — Tutorial · Ch. 2–3, queries through advanced features
- [SQLBolt · Interactive SQL lessons](https://sqlbolt.com/) — Lessons 1–12, including the join exercises

- [Watch · Harvard CS50’s Intro to Databases with SQL – Full University Course](https://www.youtube.com/watch?v=WXk7yDqsKxs)

## 4. Backend APIs & integrations

Build an endpoint that validates input and handles a slow dependency.

- [FastAPI · Tutorial](https://fastapi.tiangolo.com/tutorial/) — First Steps → Request Body, then Security → OAuth2 with JWT
- [Python · Coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html) — Coroutines → Task groups, then Timeouts
- [Pydantic · Models](https://docs.pydantic.dev/latest/concepts/models/) — Basic model usage → Nested models

- [Watch · Python FastAPI Tutorial: Full Course for Beginners - Build a Full-Stack Web App](https://www.youtube.com/watch?v=iukOehU5aF4)

## 5. Math for machine learning

Compute cosine similarity by hand and verify it in NumPy.

- [Dive into Deep Learning · Preliminaries](https://d2l.ai/chapter_preliminaries/index.html) — Linear Algebra → Calculus → Automatic Differentiation → Probability
- [NumPy · Quickstart](https://numpy.org/doc/stable/user/quickstart.html) — The basics → Broadcasting rules

- [Watch · Mathematics for Machine Learning | Full Course in One Video - Linear Algebra, Calculus & Statistics](https://www.youtube.com/watch?v=1qxoyFNmZME)

## 6. Data preparation & feature engineering

Explain how fitting a scaler on test data can bias an evaluation.

- [pandas · Introductory tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html) — Read tabular data → calculate summary statistics and combine tables
- [scikit-learn · Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html) — Standardization → encoding categorical features
- [scikit-learn · Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) — Inconsistent preprocessing → Data leakage

- [Watch · scikit-learn Pipeline and ColumnTransformer Tutorial 2026: Preprocess, Tune, Save](https://www.youtube.com/watch?v=K321evy-exY)

## 7. Machine learning fundamentals

Compare two classifiers at the same recall. Which costs less to run?

- [An Introduction to Statistical Learning · Free book](https://www.statlearning.com/) — Python edition · Ch. 2–6, 8–9 and 12
- [scikit-learn · User guide](https://scikit-learn.org/stable/user_guide.html) — Model selection · Cross-validation → scoring metrics

- [Watch · Essential Machine Learning and AI Concepts Animated](https://www.youtube.com/watch?v=PcbuKRNtCUc)

## 8. Deep learning & neural networks

Train a small network. If validation loss rises while training loss falls, explain why.

- [PyTorch · Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) — Quickstart → Save and Load the Model
- [Dive into Deep Learning · Multilayer perceptrons](https://d2l.ai/chapter_multilayer-perceptrons/index.html) — Multilayer perceptrons → Dropout

- [Watch · MIT Introduction to Deep Learning | 6.S191](https://www.youtube.com/watch?v=II4giR4vOOo)

## 9. Language models & LLM APIs

Trace one sentence from token IDs to a next-token distribution.

- [Hugging Face · How transformers work](https://huggingface.co/learn/llm-course/chapter1/4) — Language models → attention layers and the original architecture
- [OpenAI · Text generation](https://developers.openai.com/api/docs/guides/text) — First Responses API example → message roles and instructions

- [Watch · Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI)

## 10. Prompt engineering

Test a prompt on unseen inputs and explain a failure.

- [OpenAI · Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) — Message roles → examples and relevant context

- [Watch · Prompt engineering essentials: Getting better results from LLMs | Tutorial](https://www.youtube.com/watch?v=LAF-lACf2QY)

## 11. Context engineering

Move the same evidence to three positions and compare answers.

- [Anthropic · Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Context vs. prompting → long-horizon tasks and compaction
- [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/) — PDF · Multi-document QA through key-value retrieval

- [Watch · Context Engineering for Agents](https://www.youtube.com/watch?v=4GiqzUHD5AA)

## 12. Retrieval engineering & RAG

Separate a retrieval miss from a generation error using one trace.

- [LangChain · Retrieval and RAG](https://docs.langchain.com/oss/python/langchain/retrieval) — Building a knowledge base → retrieval pipeline → hybrid RAG
- [Qdrant · Hybrid queries and RRF](https://qdrant.tech/documentation/concepts/hybrid-queries/) — Prefetch examples → reciprocal rank fusion
- [pgvector · Indexes and hybrid search](https://github.com/pgvector/pgvector) — README · Querying → Indexing, then Hybrid Search
- [IndicIRSuite](https://aclanthology.org/2024.acl-short.46/) — PDF · Dataset construction through retrieval experiments

- [Watch · Production RAG with LangChain & Vector Databases – Full Course](https://www.youtube.com/watch?v=mHxLXzYjQRE)

## 13. Structured outputs & tool engineering

Reject a valid JSON request that violates a business rule.

- [OpenAI · Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) — Introduction → handling refusals and schema errors
- [Anthropic · Writing tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) — Prototype tools → writing effective tools for agents

- [Watch · Python + AI: Function calling & structured outputs](https://www.youtube.com/watch?v=4rFVLMBwjGY)

## 14. Agent engineering & workflows

Compare a fixed workflow with an agent on the same task.

- [LangGraph · Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents) — Prompt chaining → evaluator-optimizer and agents
- [Anthropic · Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — When to use agents → workflows and autonomous agents

- [Watch · Agentic AI – Complete Course for Beginners](https://www.youtube.com/watch?v=Zy7EXDONlTY)

## 15. MCP, integrations & agent skills

Trace how a client discovers and invokes a server tool.

- [MCP · Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) — Participants → primitives and the discovery example
- [MCP Python SDK · First steps](https://py.sdk.modelcontextprotocol.io/get-started/first-steps/) — Host, client and server → Try it, then Capabilities
- [Agent Skills · Specification](https://agentskills.io/specification) — Directory structure → SKILL.md fields and progressive disclosure

- [Watch · Intro to MCP Servers – Model Context Protocol with Python Course](https://www.youtube.com/watch?v=DosHnyq78xY)

## 16. Agent memory & state management

Restore a conversation without mixing two users’ data.

- [LangChain · Memory overview](https://docs.langchain.com/oss/python/concepts/memory) — Short-term memory → types of long-term memory
- [LangChain · Long-term memory](https://docs.langchain.com/oss/python/langchain/long-term-memory) — Usage → memory storage → read and write memory in tools
- [LangGraph · Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — Threads → checkpoints and replay

- [Watch · Long-Term Memory with LangGraph](https://www.youtube.com/watch?v=fsENEq4F55Q)

## 17. Harness engineering

Resume a failed run from a checkpoint without repeating writes.

- [Anthropic · Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — Long-running agent problem → failure modes and solutions
- [OpenAI · Harness engineering](https://openai.com/index/harness-engineering/) — Empty repository → enforcing architecture and taste

- [Watch · Harness Engineering Explained: Inside the Stack Behind Antigravity, Claude Code & Cursor](https://www.youtube.com/watch?v=F8EZJAm9iO8)

## 18. Evaluation engineering

Design a test that catches bad citations despite a correct answer.

- [Anthropic · Agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — Structure of an evaluation → types of graders → capability vs. regression evals
- [Evidently AI · Ranking & retrieval metrics](https://www.evidentlyai.com/ranking-metrics/evaluating-recommender-systems) — Precision and recall at K → MRR and NDCG
- [Towards a Science of AI Agent Reliability](https://arxiv.org/pdf/2602.16666) — PDF · Abstract → dimensions of reliability and evaluation setup

- [Watch · AI Agent Evals: How to Test What Matters](https://www.youtube.com/watch?v=jefzKhIN1rk)

## 19. Observability & LLM operations

Use a trace to isolate a jump in end-to-end latency.

- [OpenTelemetry · Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) — What is observability? → distributed tracing, metrics and logs
- [Langfuse · Get started with tracing](https://langfuse.com/docs/observability/get-started) — Manual installation → Ingest your first trace

- [Watch · Tutorial: Building an Observable AI Agent With an Open Source Stack - Yosef Arbiv, Elementary](https://www.youtube.com/watch?v=MuleVbT8pOg)

## 20. Fine-tuning & ML operations

Compare an adapter against a frozen model on held-out examples.

- [Hugging Face · Fine-tuning](https://huggingface.co/docs/transformers/training) — Tokenization → loading a model → training configuration and training
- [Hugging Face · PEFT documentation](https://huggingface.co/docs/transformers/peft) — Add an adapter → choosing layers → training and resuming

- [Watch · LLM Fine-Tuning Course – From Supervised FT to RLHF, LoRA, and Multimodal](https://www.youtube.com/watch?v=CcrC5zSv1iA)

## 21. Inference engineering

Estimate KV cache size and measure first-token latency.

- [How to Scale Your Model · Inference](https://jax-ml.github.io/scaling-book/inference/) — Basics → latency, throughput and memory estimates
- [vLLM · Optimization and tuning](https://docs.vllm.ai/en/stable/configuration/optimization/) — GPU Memory Utilization → Chunked Prefill → Parallelism Strategies

- [Watch · Tour De Force: LLM Inference Optimization From Simple To Sophisticated - Christin Pohl, Microsoft](https://www.youtube.com/watch?v=sWgrAsKM9j8)

## 22. Deployment & cloud engineering

Package an API and demonstrate rollback after a failed release.

- [Docker · Containers and Compose](https://docs.docker.com/get-started/workshop/02_our_app/) — What is a container? → run a multi-container app with Compose
- [GitHub Actions · Python CI](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) — Workflow template → choose Python versions → install dependencies and test
- [AWS · Bedrock user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) — Overview → Quickstart and supported models

- [Watch · DevOps Project: CI/CD Pipeline with GitHub Actions, Docker & AWS EC2 in 4 steps](https://www.youtube.com/watch?v=RGpFgiIf4s8)

## 23. AI security & reliability engineering

Test that an agent rejects a tool request outside the user’s permissions.

- [OWASP · Generative AI risks](https://genai.owasp.org/llm-top-10/) — LLM01–LLM10 · Read each risk and its mitigations
- [OWASP · Agentic applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — Open the report · ASI01–ASI10, including the safeguards

- [Watch · OWASP Top 10 for LLM Apps: 10 AI Security Risks Builders Miss](https://www.youtube.com/watch?v=04lMdOlQY64)

## 24. AI system design

Sketch an AI service with a latency target, fallback and cost limit.

- [Google · Framing an ML problem](https://developers.google.com/machine-learning/problem-framing/ml-framing) — Define the ideal outcome → identify output type → define success metrics
- [Google Cloud · AI system design](https://cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) — Define your requirements → single-agent and multi-agent patterns
- [Google SRE · Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — Indicators → choosing and setting objectives

- [Watch · Personalized Newsfeed system: ML System Design Interview with a Google Engineer](https://www.youtube.com/watch?v=QRis9HgyuR0)

# AI Research

## 1. Proofs & discrete mathematics

Prove a loop invariant using a base case and induction step.

- [Discrete Mathematics · 4th edition](https://discrete.openmathbooks.org/dmoi4.html) — Online book · Proof techniques, then Proof by Induction

- [Watch · Discrete Mathematics Course for Beginners](https://www.youtube.com/watch?v=G9JxuWk7BDA)

## 2. Linear algebra for research

Recover a low-rank matrix using SVD and quantify its error.

- [Mathematics for Machine Learning](https://mml-book.github.io/) — Free PDF · Ch. 2–4 on algebra and decomposition, then Ch. 10 on PCA

- [Watch · All of Linear Algebra in One Video (Full Course)](https://www.youtube.com/watch?v=BAqBMEMrKQo)

## 3. Calculus & automatic differentiation

Derive a gradient by hand and compare it with autograd.

- [Stanford CS231n 2026 · Neural networks and backpropagation](https://cs231n.stanford.edu/slides/2026/lecture_4.pdf) — Lecture 4 · Forward computation → chain rule → backpropagation examples
- [PyTorch · Automatic differentiation](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html) — Computational graphs → computing gradients and disabling tracking

- [Watch · Stanford CS231N | Spring 2025 | Lecture 4: Neural Networks and Backpropagation](https://www.youtube.com/watch?v=25zD5qJHYsk)

## 4. Probability & random variables

Compute a conditional probability and check it by simulation.

- [Introduction to Probability · Online textbook](https://probabilitycourse.com/) — Ch. 1–5 · Probability basics through joint distributions

- [Watch · Lecture 21: Random Variables](https://www.youtube.com/watch?v=WXIOdgaLCNM)

## 5. Statistical inference

Explain what a 95% confidence interval means across repeated samples.

- [OpenIntro · Modern Statistics, 2nd edition](https://openintro-ims.netlify.app/) — Ch. 11–15 on inference, then 19–21 on comparing means

- [Watch · Confidence Interval Estimation - Part 1](https://www.youtube.com/watch?v=1vP7MKblYps)

## 6. Information theory

Compute KL divergence in both directions for two distributions.

- [Dive into Deep Learning · Information theory](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html) — Entropy → cross-entropy and KL divergence

- [Watch · Deep Learning — Information Theory: Entropy, Cross-Entropy, KL Divergence & MLE | 1.4 Deep Dive](https://www.youtube.com/watch?v=5mwuK03I950)

## 7. Optimization theory

Prove squared loss is convex for linear regression and test two step sizes.

- [Stanford EE364a · Convex optimization](https://web.stanford.edu/class/ee364a/lectures.html) — Convex sets → convex functions → optimization problems, then unconstrained minimization

- [Watch · Lec 07. Scaling Rules for Optimization](https://www.youtube.com/watch?v=VcGPE4s_oNw)

## 8. Statistical learning theory

Explain how model capacity affects a generalization bound.

- [MIT 6.7960 · Generalization](https://ocw.mit.edu/courses/6-7960-deep-learning-fall-2024/resources/lecture-notes/) — Open lecture 6 on generalization, then 17 on distribution shifts

- [Watch · Lec 06. Generalization Theory](https://www.youtube.com/watch?v=EiO8BBa-xdc)

## 9. Training dynamics

Diagnose unstable training from gradient norms and loss curves.

- [Stanford CS231n 2026 · Regularization and optimization](https://cs231n.stanford.edu/slides/2026/lecture_3.pdf) — Lecture 3 · Regularization → stochastic gradient descent and adaptive optimizers

- [Watch · Stanford CS231N | Spring 2025 | Lecture 3: Regularization and Optimization](https://www.youtube.com/watch?v=dyNGd06MWn4)

- [Watch · Lec 02. How to Train a Neural Net](https://www.youtube.com/watch?v=vidCX_dMCu0)

## 10. Representation learning

Test frozen features with a linear classifier.

- [Stanford CS231n 2026 · Self-supervised learning](https://cs231n.stanford.edu/slides/2026/lecture_12.pdf) — Lecture 12 · Pretext tasks → contrastive learning and learned representations

- [Watch · Stanford CS231N | Spring 2025 | Lecture 12: Self-Supervised Learning](https://www.youtube.com/watch?v=4howBU7THbM)

## 11. Vision & multimodal learning

Explain how an image and text become comparable vectors.

- [Stanford CS231n 2026 · Vision and language](https://cs231n.stanford.edu/slides/2026/lecture_16.pdf) — Lecture 16 · Image and text representations → multimodal models

- [Watch · Stanford CS25: Transformers United V6 I From Language Models to Native Multimodal Intelligence](https://www.youtube.com/watch?v=NDdc39KYqDU)

- [Watch · Introduction to Vision Language Models (VLM)](https://www.youtube.com/watch?v=2JairFgKPb4)

## 12. Probabilistic generative models

Compare how a VAE and a GAN learn to generate images.

- [Stanford CS231n 2026 · Generative models](https://cs231n.stanford.edu/slides/2026/lecture_13.pdf) — Lecture 13 · Autoregressive models, VAEs and adversarial training

- [Watch · Lec 14. Generative Models: Basics](https://www.youtube.com/watch?v=hJlrAHqGOS8)

## 13. Diffusion & flow matching

Draw the training target and sampling path for each method.

- [MIT 6.S184 · Flow matching and diffusion](https://diffusion.csail.mit.edu/2026/docs/lecture_notes.pdf) — Lecture notes · Sections 1–3, through the marginal vector field
- [Stanford CS231n 2026 · Diffusion models](https://cs231n.stanford.edu/slides/2026/lecture_14.pdf) — Lecture 14 · Forward noising → reverse process and sampling

- [Watch · MIT 6.S184: Flow Matching and Diffusion Models - Lecture 01 - Flow and Diffusion Models (2026)](https://www.youtube.com/watch?v=9eJQQVrUUoI)

## 14. Transformer architecture research

Compare attention variants at a fixed memory budget.

- [Stanford CS231n 2026 · Attention and transformers](https://cs231n.stanford.edu/slides/2026/lecture_8.pdf) — Lecture 8 · Self-attention → multi-head attention and transformer layers
- [PyTorch · Scaled dot product attention](https://docs.pytorch.org/tutorials/intermediate/scaled_dot_product_attention_tutorial.html) — Fused implementations → hardware dependence and causal attention

- [Watch · Stanford CS336 Lang. Modeling from Scratch | Spring 2025 | Lec. 3: Architectures, Hyperparameters](https://www.youtube.com/watch?v=ptFiH_bHnJw)

- [Watch · Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY)

## 15. Language model pretraining

Choose model size and token count under a fixed compute budget.

- [Stanford CS336 · Language modeling from scratch](https://cs336.stanford.edu/) — CS336 2026 · Assignments 1, 3 and 4 on basics, scaling and data
- [Training Compute-Optimal Large Language Models](https://arxiv.org/pdf/2203.15556) — PDF · §2–4, compute allocation through Chinchilla
- [The FineWeb datasets](https://arxiv.org/pdf/2406.17557) — PDF · Data processing through filtering ablations

- [Watch · Stanford CS336 Language Modeling from Scratch | Spring 2026 | Lecture 11:  Scaling Laws](https://www.youtube.com/watch?v=vTfEyOyzV9E)

- [Watch · Scaling Laws Explained: Why Bigger Language Models Get Predictably Better (+ Chinchilla)](https://www.youtube.com/watch?v=BerZxjYOKsg)

## 16. Reinforcement learning

Compute a discounted return and explain how DQN updates an action value.

- [PyTorch · Deep Q-learning](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html) — Replay memory → DQN algorithm → training loop

- [Watch · MIT 6.S191: Reinforcement Learning](https://www.youtube.com/watch?v=1ij3dweHu-0)

## 17. Post-training & alignment

Choose an alignment method for ranked pairs versus verifiable tasks.

- [Hugging Face TRL · DPO](https://huggingface.co/docs/trl/dpo_trainer) — Overview → preference data format → computing the loss
- [Hugging Face TRL · GRPO](https://huggingface.co/docs/trl/grpo_trainer) — Overview → generating completions, advantages and loss
- [Stanford CS336 · Alignment and reasoning](https://github.com/stanford-cs336/assignment5-alignment) — Open the assignment PDF · Supervised fine-tuning through reinforcement learning

- [Watch · Stanford CS336 Language Modeling from Scratch | Spring 2025 | Lecture 15: Alignment - SFT/RLHF](https://www.youtube.com/watch?v=Dfu7vC9jo4w)

- [Watch · Direct Preference Optimization (DPO) explained: Bradley-Terry model, log probabilities, math](https://www.youtube.com/watch?v=hvGa5Mba4c8)

## 18. Interpretability & robustness

Distinguish a predictive probe from a causal intervention.

- [How to use and interpret activation patching](https://arxiv.org/pdf/2404.15255) — PDF · Introduction → worked interventions and interpretation pitfalls

- [Watch · The Story of Mech Interp](https://www.youtube.com/watch?v=kkfLHmujzO8)

## 19. Paper reading & prior work

State a paper’s claim, supporting evidence and weakest assumption.

- [Keshav · How to Read a Paper](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf) — PDF · First pass → third pass, then the literature survey

- [Watch · How to Read a Research Paper in 3 Simple Passes](https://www.youtube.com/watch?v=MXO-hDF72WM)

## 20. Reproduction & replication

Run one experiment twice and record the data version, parameters and metric differences.

- [MLflow · Tracking experiments](https://mlflow.org/docs/latest/ml/getting-started/quickstart/) — Steps 1–5 · Set up tracking, train, inspect a run and log metadata
- [Best practices for ML experimentation](https://arxiv.org/pdf/2511.21354) — PDF · Read the experimental design and reporting recommendations

- [Watch · Getting Started with MLflow: MLflow Dataset Tracking](https://www.youtube.com/watch?v=BoTbLWWV-wA)

## 21. Research questions & data design

Define the population, collection process and likely sampling bias.

- [Hugging Face · Dataset cards](https://huggingface.co/docs/hub/datasets-cards) — What are dataset cards? → metadata and the creation guide
- [Datasheets for Datasets](https://arxiv.org/pdf/1803.09010) — PDF · Questions on motivation through maintenance

- [Watch · How to Create an LLM Dataset | FineWeb Overview](https://www.youtube.com/watch?v=vB9pHTZKoGQ)

## 22. Controlled experiments & analysis

Choose a paired test and identify the independent sampling unit.

- [SciPy · Bootstrap confidence intervals](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html) — Parameters → examples, including paired samples
- [SciPy · Permutation tests](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html) — Permutation types → paired tests and worked examples

- [Watch · Bootstrap Methods Explained: Resampling for Inference](https://www.youtube.com/watch?v=5aLeFVbVoJg)

## 23. Scientific writing, peer review & release

Write one defensible claim with its uncertainty and limitations.

- [NeurIPS · Paper checklist](https://neurips.cc/public/guides/PaperChecklist) — Claims → experimental reproducibility → statistical significance
- [NeurIPS 2026 · Reviewer guidelines](https://neurips.cc/Conferences/2026/ReviewerGuidelines) — General guidelines · Quality → clarity → significance → originality

- [Watch · How to Write a Research Paper (You're Writing It in the Wrong Order)](https://www.youtube.com/watch?v=A3OLu0pNEFw)

# Hardware & Chips

## 1. Circuits, semiconductors & CMOS

Draw a CMOS inverter and explain why its output changes with the input.

- [ETH Zürich 2026 · Transistors and gates](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Fundamentals%2C%20Transistors%2C%20Gates) — Schedule → L1 PDF · Start at transistors and finish with CMOS logic gates

- [Watch · Digital Design & Comp. Arch.: Lecture1: Introduction: Fundamentals, Transistors, Gates (Spring 2026)](https://www.youtube.com/watch?v=M2rdcGH53k4)

## 2. Binary arithmetic & numerical formats

Encode a negative integer and show a floating-point rounding error.

- [Berkeley CS61C · Number representation](https://notes.cs61c.org/content/number-rep) — Number representation · Digital data → two’s complement
- [NVIDIA · Floating point and IEEE 754](https://docs.nvidia.com/cuda/floating-point/index.html) — §2.1–2.3 · Formats, operations and fused multiply-add

- [Watch · 2.3 : Floating Point Representation](https://www.youtube.com/watch?v=ubaynZnDMA8)

## 3. Combinational logic

Build an adder from a truth table and verify every input.

- [ETH Zürich 2026 · Combinational logic](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=L2%3A%20Combinational%20Logic) — Schedule → L2 PDF · Logic gates through combinational circuits
- [Berkeley CS61C · Combinational logic](https://notes.cs61c.org/content/sds-combinational-logic) — Common logic gates → designing combinational logic

- [Watch · Digital Design & Comp. Arch: L2: Transistors, Gates, Combinational Logic (Spring 2026)](https://www.youtube.com/watch?v=EbvYrjx26QI)

## 4. Sequential logic & timing

Calculate setup slack and draw a register timing diagram.

- [ETH Zürich 2026 · Timing and verification](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Timing%20%26%20Verification) — Schedule → L6 PDF · Clock timing through setup and hold analysis
- [Berkeley CS61C · Synchronous digital systems & state](https://notes.cs61c.org/content/sds-state) — The clock → signals and waveforms, then registers in the same unit

- [Watch · Digital Design & Comp. Arch: L6: Timing & Verification (Spring 2026)](https://www.youtube.com/watch?v=smY30P4inhk)

## 5. C and C++ for systems

Trace a memory allocation and find a dangling pointer.

- [CS50x 2026 · Memory](https://cs50.harvard.edu/x/notes/4/) — Memory → pointer arithmetic → malloc and Valgrind
- [Learn C++ · Written tutorials](https://www.learncpp.com/) — Ch. 12 · References and pointers

- [Watch · CS50 Fall 2025 - Lecture 4 - Memory (live, unedited)](https://www.youtube.com/watch?v=aQFbviJheVE)

## 6. CPU architecture & RISC-V

Trace a load instruction from fetch to register writeback.

- [Berkeley CS61C · CPU datapath & RISC-V](https://notes.cs61c.org/content/datapath/) — Datapath · Instruction decoding through single-cycle control
- [RISC-V · RV32I specification](https://docs.riscv.org/reference/isa/unpriv/rv32.html) — RV32I · Registers through loads, stores and branches

- [Watch · RISC-V Single Cycle Datapath](https://www.youtube.com/watch?v=IaEwQlMPvfw)

## 7. Memory hierarchy & operating systems

Trace a memory access through page translation and cache lookup.

- [ETH Zürich 2026 · Memory hierarchy and caches](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Memory%20Hierarchy%20and%20Caches) — Schedule → L22 PDF · Memory hierarchy through cache mapping
- [OSTEP · Virtual memory and paging](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf) — Paging introduction · Address translation through page tables

- [Watch · Digital Design & Comp. Arch: L22: Memory Hierarchy and Caches (Spring 2026)](https://www.youtube.com/watch?v=l2_TNDtrafI)

## 8. Parallel architecture

Identify a race and explain where synchronization belongs.

- [Berkeley CS61C · Parallelism (MIMD/TLP)](https://notes.cs61c.org/content/parallel-tlp) — Multicore processors → use cases for thread-level parallelism
- [OSTEP · Concurrency and threads](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) — Concurrency · Thread creation through shared-data races

- [Watch · PPCES 2025 - Introduction into Parallel Computing](https://www.youtube.com/watch?v=4ju-AiXX0zI)

## 9. Performance measurement

Predict a kernel’s bottleneck and compare with measured throughput.

- [How to Scale Your Model · Rooflines](https://jax-ml.github.io/scaling-book/roofline/) — Where does the time go? → visualizing rooflines and worked examples
- [MLSys · Performance equations](https://mlsysbook.ai/mlsysim/math.html) — §1 · Roofline model, latency and arithmetic intensity

- [Watch · Roofline Model and Performance Engineering](https://www.youtube.com/watch?v=mdcr2dhSuZQ)

## 10. GPU architecture

Explain why a larger block can reduce occupancy.

- [NVIDIA · CUDA programming model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html) — §1.2.1–1.2.3 · Hardware, thread blocks, warps and GPU memory

- [Watch · How a GPU Really Works: Intro to CUDA, From an iPhone to an H100](https://www.youtube.com/watch?v=Nn5XlSwVlOw)

## 11. CUDA programming

Launch vector addition and handle the last partial block.

- [NVIDIA · Introduction to CUDA C++](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/intro-to-cuda-cpp.html) — §2.1.1–2.1.3 · Compilation, launching kernels and memory
- [NVIDIA · Writing SIMT kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html) — §2.3.1–2.3.3 · Thread hierarchy, synchronization and device memory

- [Watch · Digital Design & Comp. Arch: L20b: GPU Programming (Spring 2026)](https://www.youtube.com/watch?v=m3RYYOH_xWU)

## 12. GPU memory & kernel tuning

Measure the effect of reordering memory accesses.

- [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) — Memory optimizations · Coalesced access through shared memory
- [Nsight Compute · Profiling guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) — Sections and rules → memory workload analysis

- [Watch · GPU Memory Coalescing Explained: Warp-Level Optimization, Alignment Rules, and Cache Behavior](https://www.youtube.com/watch?v=zdzg0m279zA)

## 13. Matrix multiplication & attention kernels

Explain which memory transfers tiled attention eliminates.

- [NVIDIA · Matrix multiplication guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html) — Math and memory limits → tile and wave quantization
- [Triton · Fused attention](https://triton-lang.org/main/getting-started/tutorials/06-fused-attention.html) — Forward kernel → attention wrapper and correctness tests
- [FlashAttention-4](https://arxiv.org/pdf/2603.05451) — PDF · Introduction → algorithm and kernel pipeline design

- [Watch · Flash Attention Full Walkthrough](https://www.youtube.com/watch?v=rChSXj02LJc)

## 14. Compilers & Triton

Write a masked Triton kernel and check boundary sizes.

- [Triton · Written tutorials](https://triton-lang.org/main/getting-started/tutorials/) — Vector addition → fused softmax and matrix multiplication
- [LLVM · MLIR Toy tutorial](https://mlir.llvm.org/docs/Tutorials/Toy/) — Ch. 1–3 · AST through high-level transformations

- [Watch · GPU Kernels From Scratch — Full Triton Course](https://www.youtube.com/watch?v=1BUxizMA0po)

## 15. Quantization & edge inference

Measure accuracy and latency before and after INT8 conversion.

- [ONNX Runtime · Model quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html) — Quantization overview → static, dynamic and debugging
- [NVIDIA · Quantized types](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/work-quantized-types.html) — Explicit quantization → quantize and dequantize layers

- [Watch · CMU Advanced NLP Spring 2025 (15): Quantization (Guest: Tim Dettmers)](https://www.youtube.com/watch?v=YXZZaje76r4)

## 16. Distributed training systems

Estimate memory saved by sharding optimizer state across workers.

- [PyTorch · Fully sharded training](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) — How FSDP2 works → model initialization and mixed precision
- [NVIDIA NCCL · Collective operations](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/collectives.html) — AllReduce → ReduceScatter

- [Watch · Distributed Training Deep Dive in 3 Hours](https://www.youtube.com/watch?v=lXhB486NWzM)

## 17. Verilog & SystemVerilog

Simulate a counter with synchronous reset and enable.

- [ETH Zürich 2026 · Hardware description languages](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Hardware%20Description%20Languages%20and%20Verilog) — Schedule → L5 PDF · Verilog modules through sequential logic
- [HDLBits · Verilog reference problems](https://hdlbits.01xz.net/wiki/Problem_sets) — Verilog Language → Circuits, combinational and sequential

- [Watch · Digital Design & Comp. Arch: L5: Hardware Description Languages and Verilog (Spring 2026)](https://www.youtube.com/watch?v=pBqAzwltquY)

## 18. RTL design & interfaces

Draw a timing trace that holds data stable under backpressure.

- [Ready/valid interface design](https://fpgacpu.ca/fpga/handshake.html) — Interfaces → avoiding loops, deadlocks and livelocks

- [Watch · AXI Protocol Handshaking Explained | VALID–READY Handshake | AMBA AXI for VLSI Beginner](https://www.youtube.com/watch?v=UJJ66wB25jI)

## 19. Design verification

Catch a signed overflow with a reference model and an assertion.

- [cocotb 2.0 · Quickstart](https://docs.cocotb.org/en/v2.0.0/quickstart.html) — Creating a test → Makefile → running a test
- [cocotb 2.0 · Testbenches](https://docs.cocotb.org/en/v2.0.0/writing_testbenches.html) — Accessing the design → assigning and reading signed values
- [SymbiYosys · Formal verification](https://symbiyosys.readthedocs.io/en/latest/) — Getting started → first formal proof

- [Watch · Cocotb Tutorial for Beginners | Learn Cocotb Basics with Python & RTL Simulation](https://www.youtube.com/watch?v=hO82L_kPCLE)

## 20. AI accelerator architecture

Map a matrix product onto an array and estimate data reuse.

- [ETH Zürich 2026 · Systolic arrays](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Systolic%20Array%20Architectures) — Schedule → L18b PDF · Array architecture through matrix multiplication
- [Gemmini architecture and software](https://github.com/ucb-bar/gemmini) — README · Architecture → scratchpad and execute controller

- [Watch · Systolic Arrays and TPU](https://www.youtube.com/watch?v=txnudN7zLb4)

## 21. FPGA prototyping

Explain a timing report and compare LUT usage for two designs.

- [ETH Zürich 2026 · FPGA lab introduction](https://safari.ethz.ch/ddca/spring2026/doku.php?id=schedule#:~:text=Introduction%20to%20the%20Labs%20and%20FPGAs) — Schedule → L4b PDF · FPGA architecture through the lab workflow
- [AMD · Vivado synthesis guide](https://docs.amd.com/r/en-US/ug901-vivado-synthesis) — Synthesis flow → constraints and utilization reports

- [Watch · How to Install Vivado & Create Your First FPGA Project | 100 Days of FPGA](https://www.youtube.com/watch?v=W8k0cfSOFbs)

## 22. ASIC design & physical layout

Follow one RTL block through synthesis, placement and routing.

- [OpenROAD · RTL to GDSII flow](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html) — Getting started → design configuration, routing and final reports
- [SkyWater SKY130 PDK documentation](https://skywater-pdk.readthedocs.io/en/main/) — Process design rules → layer definitions

- [Watch · From RTL to GDSII: VSDBabySoC Physical Design in OpenROAD (Floorplan → CTS → Route → STA)](https://www.youtube.com/watch?v=6FVPsZFDK-c)

## 23. Timing, signoff & hardware research

Find a negative slack value in a timing report and identify the failing path.

- [OpenSTA · Timing analysis examples](https://openroad.readthedocs.io/en/latest/main/openroad/sta/doc/Examples.html) — Timing analysis using SDF → multiple modes and scenes
- [MLPerf Inference · Benchmark documentation](https://docs.mlcommons.org/inference/) — Overview → pick one workload and read its performance and accuracy requirements

- [Watch · Static Timing Analysis Fundamentals Full Course — Setup, Hold, Skew & SDC (Complete)](https://www.youtube.com/watch?v=za2o93ldrVQ)
