# NeuralPath

A reading-first curriculum across AI Engineering, AI Research, Hardware & Chips, and Sales.

Complete the starred resources in each topic. When marked **★ Choose one**, either option counts. All other resources are optional.

# AI Engineering

## 1. Python & developer tools

Write a JSON reader and test what happens when a key is missing.

1. **★ Required** · [Learn Python – Interactive Course 2026](https://www.youtube.com/watch?v=kLZgQWjnUz0) — freeCodeCamp.org · video · Beginner · Start with Python syntax, functions and collections, then try reading a file.
2. **★ Required** · [Pro Git, chapters 2–3](https://git-scm.com/book/en/v2) — Pro Git · docs · Beginner · Use chapters 2–3 to commit your tested program and merge a feature branch.
3. Optional · [json — JSON encoder and decoder](https://docs.python.org/3/library/json.html) — Python Software Foundation · docs · Beginner · Decode a JSON document, then handle missing keys and malformed input separately.
4. Optional · [Getting started](https://docs.pytest.org/en/stable/getting-started.html) — pytest · docs · Beginner · Write a test for valid JSON and one for a missing key.

## 2. Data structures & algorithms

Find the top k terms in a file. Explain your memory cost.

1. **★ Required** · [Open Data Structures](https://opendatastructures.org/ods-python/) — Pat Morin · course · Beginner · Learn arrays, linked lists and hash tables before comparing sorting algorithms.
2. Optional · [Sorting algorithms in VisuAlgo](https://visualgo.net/en/sorting) — Steven Halim · VisuAlgo · docs · Beginner · Step through merge sort and quicksort on the same array. Compare the number of comparisons.
3. Optional · [Binary search](https://cp-algorithms.com/num_methods/binary_search.html) — CP-Algorithms · docs · Beginner · Search in sorted arrays → Search on arbitrary predicate

## 3. SQL & databases

Fetch the latest event per user and resolve timestamp ties.

1. **★ Required** · [SQLBolt exercises on queries and joins](https://sqlbolt.com/) — SQLBolt · course · Beginner · Complete lessons 1–12 on SELECT, filtering, joins and aggregation.
2. **★ Required** · [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) — PostgreSQL · docs · Beginner · Repeat the queries in PostgreSQL, then try transactions and window functions.
3. Optional · [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — PostgreSQL Global Development Group · docs · Advanced · Compare a sequential scan with an index scan and check the planner’s estimates.

## 4. Backend APIs & integrations

Build an endpoint that validates input and handles a slow dependency.

1. **★ Required** · [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) — FastAPI · docs · Beginner · First Steps → Request Body, then Security → OAuth2 with JWT
2. Optional · [Models](https://docs.pydantic.dev/latest/concepts/models/) — Pydantic · docs · Beginner · Basic model usage → Nested models
3. Optional · [Coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html) — Python · docs · Beginner · Read about coroutines, tasks and timeouts before making concurrent requests.
4. Optional · [Async Support](https://www.python-httpx.org/async/) — HTTPX developers · docs · Beginner · Reuse one AsyncClient across requests and close it correctly.

## 5. Math for machine learning

Compute cosine similarity by hand and verify it in NumPy.

1. **★ Required** · [NumPy arrays and broadcasting](https://numpy.org/doc/stable/user/quickstart.html) — NumPy · docs · Beginner · Practice shapes, broadcasting and vector operations in NumPy.
2. **★ Required** · [Preliminaries](https://d2l.ai/chapter_preliminaries/index.html) — Dive into Deep Learning · course · Beginner · Read the calculus and probability sections. Use automatic differentiation to check a derivative.
3. Optional · [Dot products and duality](https://www.3blue1brown.com/lessons/dot-products/) — 3Blue1Brown · video · Beginner · See why a dot product measures projection before you calculate cosine similarity.
4. Optional · [Linear Algebra Review and Reference](https://cs229.stanford.edu/lectures-spring2022/cs229-linear_algebra_review.pdf) — Zico Kolter, Chuong Do and Tengyu Ma · Stanford CS229 · course · Advanced · Work through matrix products and gradients, then check dimensions by hand.

## 6. Data preparation & feature engineering

Explain how fitting a scaler on test data can bias an evaluation.

1. **★ Required** · [Introductory tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html) — pandas · docs · Beginner · Load a table, inspect missing values and summarize columns before choosing a split.
2. **★ Required** · [Dividing the original dataset](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets) — Google · Machine Learning Crash Course · course · Beginner · Split data into training, validation and test sets. Check for duplicates across splits.
3. Optional · [Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) — scikit-learn · docs · Beginner · Look for data leakage and inconsistent transformations before building a pipeline.
4. Optional · [Column Transformer with Mixed Types](https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html) — scikit-learn developers · docs · Advanced · Train a pipeline that imputes numeric features and encodes categories without leaking test data.

## 7. Machine learning fundamentals

Compare two classifiers at the same recall. Which costs less to run?

1. **★ Required** · [Machine Learning Specialization](https://www.deeplearning.ai/specializations/machine-learning) — Andrew Ng · DeepLearning.AI · course · Beginner · Start with Course 1 on regression and classification. Continue to decision trees in Course 2.
2. Optional · [Logistic regression: Calculating a probability with the sigmoid function](https://developers.google.com/machine-learning/crash-course/logistic-regression/sigmoid-function) — Google · Machine Learning Crash Course · course · Beginner · Use this free exercise to turn a linear score into a probability before choosing a threshold.
3. Optional · [An Introduction to Statistical Learning with Applications in Python](https://www.statlearning.com/) — James et al. · docs · Advanced · Use chapters 5, 8 and 12 of the Python edition for resampling, decision trees and clustering.
4. Optional · [Post-tuning the decision threshold for cost-sensitive learning](https://scikit-learn.org/stable/auto_examples/model_selection/plot_cost_sensitive_learning.html) — scikit-learn developers · docs · Advanced · Pick a classification threshold using the cost of false positives and missed cases.

## 8. Deep learning & neural networks

Train a small network. If validation loss rises while training loss falls, explain why.

1. **★ Choose one** · [Practical Deep Learning for Coders](https://www.youtube.com/playlist?list=PLfYUBJiXbdtSvpQjSnJJ_PmDQB_VyT5iU) — Jeremy Howard · fast.ai · free video course · Beginner · Start with Lesson 1 of the free playlist. Train an image classifier and test it on your own photos.
2. **★ Choose one** · [Deep Learning Specialization](https://www.deeplearning.ai/specializations/deep-learning) — Andrew Ng · DeepLearning.AI · course · Advanced · Use Course 1 to derive backpropagation, then Course 2 to study regularization and optimization.
3. Optional · [micrograd: A tiny autograd engine](https://github.com/karpathy/micrograd) — Andrej Karpathy · repo · Beginner · Rebuild a tiny network and trace how its gradients flow backward.
4. Optional · [Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) — PyTorch · docs · Beginner · Implement a training loop in PyTorch and save a checkpoint before studying optimization.

## 9. Language models & LLM APIs

Trace one sentence from token IDs to a next-token distribution.

1. **★ Required** · [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) — Andrej Karpathy · video · Beginner · Follow the path from text to tokens, training and generation.
2. **★ Required** · [Text generation](https://developers.openai.com/api/docs/guides/text) — OpenAI · docs · Beginner · First Responses API example → message roles and instructions
3. Optional · [Chat templates](https://huggingface.co/docs/transformers/en/chat_templating) — Hugging Face · docs · Beginner · Compare the tokens two chat models expect for the same conversation.

## 10. Prompt engineering

Test a prompt on unseen inputs and explain a failure.

1. **★ Required** · [Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) — Google · Gemini API · docs · Beginner · Compare a direct instruction with a few examples while keeping the task fixed.
2. Optional · [Prompt engineering essentials: Getting better results from LLMs | Tutorial](https://www.youtube.com/watch?v=LAF-lACf2QY) — GitHub · video · Beginner · Try the examples with your own inputs and compare the responses.

## 11. Context engineering

Move the same evidence to three positions and compare answers.

1. **★ Required** · [Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Anthropic · docs · Beginner · Context vs. prompting → long-horizon tasks and compaction
2. Optional · [Compaction](https://developers.openai.com/api/docs/guides/compaction) — OpenAI · docs · Beginner · Follow the compaction example to manage a conversation that outgrows its context window.
3. Optional · [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/) — Liu et al. · paper · Advanced · PDF · Multi-document QA through key-value retrieval
4. Optional · [LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://arxiv.org/abs/2310.05736) — Huiqiang Jiang et al. · paper · Advanced · Compare how much context can be removed before answer quality drops.

## 12. Retrieval engineering & RAG

Separate a retrieval miss from a generation error using one trace.

1. **★ Required** · [Simple RAG for GitHub issues using Hugging Face Zephyr and LangChain](https://huggingface.co/learn/cookbook/en/rag_zephyr_langchain) — Maria Khalusova · Hugging Face · docs · Beginner · Build a search and answer pipeline over GitHub issues using the example notebook.
2. Optional · [Hybrid queries and RRF](https://qdrant.tech/documentation/concepts/hybrid-queries/) — Qdrant · docs · Advanced · Prefetch examples → reciprocal rank fusion
3. Optional · [IndicIRSuite](https://aclanthology.org/2024.acl-short.46/) — Saiful Haq et al. · paper · Advanced · Check how multilingual retrieval is measured before changing the retriever.
4. Optional · [Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884) — Shi-Qi Yan et al. · paper · Advanced · Study how retrieval quality determines whether to keep or replace retrieved evidence.

## 13. Structured outputs & tool engineering

Reject a valid JSON request that violates a business rule.

1. **★ Required** · [Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) — OpenAI · docs · Beginner · Introduction → handling refusals and schema errors
2. **★ Required** · [Function calling](https://developers.openai.com/api/docs/guides/function-calling) — OpenAI · docs · Beginner · Trace one tool call from its parameter schema to the result sent back to the model.
3. Optional · [Writing tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) — Anthropic · docs · Advanced · Prototype tools → writing effective tools for agents

## 14. Agent engineering & workflows

Compare a fixed workflow with an agent on the same task.

1. **★ Required** · [Understanding AI Agents through the Thought-Action-Observation Cycle](https://huggingface.co/learn/agents-course/en/unit1/agent-steps-and-structure) — Hugging Face · course · Beginner · Follow one agent through a decision, a tool call and the resulting observation.
2. **★ Required** · [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents) — LangGraph · docs · Advanced · Prompt chaining → evaluator-optimizer and agents
3. Optional · [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — Anthropic · docs · Beginner · Compare routing, parallelization and orchestration before choosing an agent design.

## 15. MCP, integrations & agent skills

Trace how a client discovers and invokes a server tool.

1. **★ Required** · [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) — MCP · docs · Beginner · Identify the host, client and server. Follow one capability negotiation.
2. **★ Required** · [Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server) — Model Context Protocol · docs · Beginner · Implement a small server and connect a client to its tools.
3. Optional · [Building Your First Skill](https://huggingface.co/learn/context-course/en/unit1/building-skills) — Hugging Face · course · Advanced · Package a skill with instructions, scripts and activation tests.

## 16. Agent memory & state management

Restore a conversation without mixing two users’ data.

1. **★ Required** · [Memory overview](https://docs.langchain.com/oss/python/concepts/memory) — LangChain · docs · Beginner · Short-term memory → types of long-term memory
2. Optional · [State: The Session’s Scratchpad](https://adk.dev/sessions/state/) — Google ADK · docs · Beginner · Compare session, user and application state in a working agent.
3. Optional · [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — LangGraph · docs · Advanced · Restore a thread from a checkpoint after an interrupted run.
4. Optional · [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Charles Packer et al. · paper · Advanced · Trace how an agent moves information between active context and external storage.

## 17. Harness engineering

Resume a failed run from a checkpoint without repeating writes.

1. **★ Required** · [Harness Engineering Explained: Inside the Stack Behind Antigravity, Claude Code & Cursor](https://www.youtube.com/watch?v=F8EZJAm9iO8) — Google Cloud Tech · video · Beginner · Identify the execution loop and the tools around the model.
2. **★ Required** · [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — Anthropic · docs · Advanced · Long-running agent problem → failure modes and solutions
3. Optional · [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) — Anthropic · docs · Advanced · See how parallel agents coordinate tasks and use tests to detect broken changes.

## 18. Evaluation engineering

Design a test that catches bad citations despite a correct answer.

1. **★ Required** · [Agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — Anthropic · docs · Beginner · Structure of an evaluation → types of graders → capability vs. regression evals
2. **★ Required** · [Observability and Evaluation of Agents](https://huggingface.co/learn/agents-course/en/bonus-unit2/monitoring-and-evaluating-agents-notebook) — Hugging Face · course · Beginner · Instrument an agent and compare feedback from live traces with offline evaluation.
3. Optional · [Ranking & retrieval metrics](https://www.evidentlyai.com/ranking-metrics/evaluating-recommender-systems) — Evidently AI · docs · Advanced · Apply precision and recall at K to a ranked set before evaluating generated answers.
4. Optional · [Ragas: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217) — Shahul Es et al. · paper · Advanced · Separate retrieval relevance from answer faithfulness when diagnosing failures.

## 19. Observability & LLM operations

Use a trace to isolate a jump in end-to-end latency.

1. **★ Required** · [Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) — OpenTelemetry · docs · Beginner · What is observability? → distributed tracing, metrics and logs
2. **★ Required** · [Get started with tracing](https://langfuse.com/docs/observability/get-started) — Langfuse · docs · Beginner · Manual installation → Ingest your first trace
3. Optional · [Model Usage & Cost Tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking) — Langfuse · docs · Advanced · Record token usage and compare costs across model calls in a trace.

## 20. Fine-tuning & ML operations

Compare an adapter against a frozen model on held-out examples.

1. **★ Required** · [Fine-tuning a model with the Trainer API](https://huggingface.co/learn/llm-course/en/chapter3/3) — Hugging Face · course · Beginner · Prepare a dataset and run a training loop with evaluation metrics.
2. Optional · [PEFT documentation](https://huggingface.co/docs/transformers/peft) — Hugging Face · docs · Beginner · Add an adapter → choosing layers → training and resuming
3. Optional · [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314) — Tim Dettmers et al. · paper · Advanced · Follow how a frozen four-bit model can be fine-tuned with trainable adapters.

## 21. Inference engineering

Estimate KV cache size and measure first-token latency.

1. **★ Required** · [Inference](https://jax-ml.github.io/scaling-book/inference/) — How to Scale Your Model · course · Beginner · Separate prefill from decoding and identify the latency bottleneck.
2. Optional · [Cache strategies](https://huggingface.co/docs/transformers/en/kv_cache) — Hugging Face · docs · Beginner · Choose a cache by comparing memory use, context length and speed.
3. Optional · [Optimization and tuning](https://docs.vllm.ai/en/stable/configuration/optimization/) — vLLM · docs · Advanced · GPU Memory Utilization → Chunked Prefill → Parallelism Strategies
4. Optional · [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) — Woosuk Kwon et al. · paper · Advanced · Trace how paged attention allocates memory as concurrent requests grow.

## 22. Deployment & cloud engineering

Package an API and demonstrate rollback after a failed release.

1. **★ Required** · [Write your first Dockerfile](https://docs.docker.com/learn/content/write-your-first-dockerfile/) — Docker · docs · Beginner · Build an image from a Dockerfile and run the resulting container.
2. **★ Required** · [Python CI](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) — GitHub Actions · repo · Beginner · Workflow template → choose Python versions → install dependencies and test
3. Optional · [Containers and Compose](https://docs.docker.com/get-started/workshop/02_our_app/) — Docker · docs · Beginner · Run your image, expose its port and check its logs.

## 23. AI security & reliability engineering

Test that an agent rejects a tool request outside the user’s permissions.

1. **★ Required** · [Generative AI risks](https://genai.owasp.org/llm-top-10/) — OWASP · docs · Beginner · LLM01–LLM10 · Read each risk and its mitigations
2. **★ Required** · [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) — Anthropic · docs · Beginner · Separate untrusted content from instructions and limit what tools can do.
3. Optional · [Agentic applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — OWASP · docs · Advanced · Open the report · ASI01–ASI10, including the safeguards

## 24. AI system design

Sketch an AI service with a latency target, fallback and cost limit.

1. **★ Required** · [Framing an ML problem](https://developers.google.com/machine-learning/problem-framing/ml-framing) — Google · course · Beginner · Define the ideal outcome → identify output type → define success metrics
2. **★ Required** · [Building LLM applications for production](https://huyenchip.com/2023/04/11/llm-engineering.html) — Chip Huyen · docs · Advanced · Map the latency, cost and evaluation tradeoffs of a production LLM application.
3. Optional · [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — Google SRE · docs · Advanced · Indicators → choosing and setting objectives
4. Optional · [Personalized Newsfeed system: ML System Design Interview with a Google Engineer](https://www.youtube.com/watch?v=QRis9HgyuR0) — interviewing.io · video · Advanced · Apply the design choices to a newsfeed system and explain the tradeoffs.

# AI Research

## 1. Proofs & discrete mathematics

Prove a loop invariant using a base case and induction step.

1. **★ Required** · [Discrete Mathematics · 4th edition](https://discrete.openmathbooks.org/dmoi4.html) — Oscar Levin · course · Beginner · Online book · Proof techniques, then Proof by Induction
2. Optional · [Lecture 2: Induction](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/resources/lecture-2-induction/) — MIT 6.042J · video · Beginner · Identify the base case and the precise claim needed for the induction step.

## 2. Linear algebra for research

Recover a low-rank matrix using SVD and quantify its error.

1. **★ Required** · [Mathematics for Machine Learning](https://mml-book.github.io/) — Deisenroth, Faisal and Ong · course · Beginner · Work through chapters 2–3 on vector spaces, bases and projections.
2. Optional · [Eigenvectors and eigenvalues](https://www.3blue1brown.com/lessons/eigenvalues/) — 3Blue1Brown · video · Beginner · Visualize which directions a matrix leaves unchanged up to scale.
3. Optional · [Lecture 29: Singular Value Decomposition](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/) — Gilbert Strang · MIT 18.06 · video · Advanced · Work through a singular value decomposition and connect it to the geometry of a matrix.

## 3. Calculus & automatic differentiation

Derive a gradient by hand and compare it with autograd.

1. **★ Required** · [Neural networks and backpropagation](https://cs231n.stanford.edu/slides/2026/lecture_4.pdf) — Stanford CS231n 2026 · course · Beginner · Follow the chain rule through a computational graph before implementing it.
2. **★ Required** · [Automatic differentiation](https://docs.jax.dev/en/latest/automatic-differentiation.html) — JAX authors · docs · Beginner · Compute a gradient with grad and check it against finite differences.

## 4. Probability & random variables

Compute a conditional probability and check it by simulation.

1. **★ Required** · [Introduction to Probability](https://probabilitycourse.com/) — Hossein Pishro-Nik · course · Beginner · Ch. 1–5 · Probability basics through joint distributions
2. Optional · [Lecture 21: Random Variables](https://www.youtube.com/watch?v=WXIOdgaLCNM) — MIT OpenCourseWare · video · Beginner · Follow the examples of random variables and distributions.
3. Optional · [Bayes’ theorem, the geometry of changing beliefs](https://www.3blue1brown.com/lessons/bayes-theorem/) — 3Blue1Brown · video · Beginner · Update a prior by drawing the evidence as areas in a diagram.

## 5. Statistical inference

Explain what a 95% confidence interval means across repeated samples.

1. **★ Required** · [Modern Statistics, 2nd edition](https://openintro-ims.netlify.app/) — OpenIntro · course · Beginner · Read the sampling and inference sections before constructing an interval.
2. Optional · [Confidence Intervals](https://inferentialthinking.com/chapters/13/3/confidence-intervals/index.html) — UC Berkeley · Data 8 · course · Beginner · Build an interval from resamples and interpret its coverage.

## 6. Information theory

Compute KL divergence in both directions for two distributions.

1. **★ Required** · [Information theory](https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html) — Dive into Deep Learning · course · Beginner · Entropy → cross-entropy and KL divergence
2. Optional · [Perplexity of fixed-length models](https://huggingface.co/docs/transformers/en/perplexity) — Hugging Face · docs · Beginner · Compare disjoint chunks with sliding windows when calculating perplexity.

## 7. Optimization theory

Prove squared loss is convex for linear regression and test two step sizes.

1. **★ Required** · [Convex optimization](https://web.stanford.edu/class/ee364a/lectures.html) — Stanford EE364a · course · Beginner · Start with convex sets and convex functions, then study optimality conditions.
2. Optional · [Landscapes and Gradient Descent](https://d2l.ai/chapter_optimization/gd.html) — Dive into Deep Learning · course · Beginner · Change the step size and watch how the optimization path changes.
3. Optional · [Lec 07. Scaling Rules for Optimization](https://www.youtube.com/watch?v=VcGPE4s_oNw) — MIT OpenCourseWare · video · Advanced · Relate learning rate choices to training at larger scales.

## 8. Statistical learning theory

Explain how model capacity affects a generalization bound.

1. **★ Required** · [Lec 06. Generalization Theory](https://www.youtube.com/watch?v=EiO8BBa-xdc) — MIT OpenCourseWare · video · Beginner · Identify the gap between training error and population risk.
2. Optional · [Uniform Convergence and Generalization](https://d2l.ai/chapter_mdl-probability-statistics/mdl-generalization-bounds.html) — Dive into Deep Learning · course · Advanced · Follow the argument from concentration for one predictor to uniform convergence.

## 9. Training dynamics

Diagnose unstable training from gradient norms and loss curves.

1. **★ Required** · [Lec 02. How to Train a Neural Net](https://www.youtube.com/watch?v=vidCX_dMCu0) — MIT OpenCourseWare · video · Beginner · Follow the training loop and learn how to diagnose unstable loss curves.
2. Optional · [Regularization and optimization](https://cs231n.stanford.edu/slides/2026/lecture_3.pdf) — Stanford CS231n 2026 · course · Advanced · Lecture 3 · Regularization → stochastic gradient descent and adaptive optimizers
3. Optional · [Adam-mini: Use Fewer Learning Rates To Gain More](https://arxiv.org/abs/2406.16793) — Yushun Zhang et al. · paper · Advanced · Examine when parameters can share a learning rate without destabilizing training.

## 10. Representation learning

Test frozen features with a linear classifier.

1. **★ Required** · [Self-supervised learning](https://cs231n.stanford.edu/slides/2026/lecture_12.pdf) — Stanford CS231n 2026 · course · Beginner · Study how pretext tasks produce useful representations.
2. Optional · [Transfer Learning for Computer Vision](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) — PyTorch · Sasank Chilamkurthy · docs · Beginner · Compare a frozen feature extractor with a fully fine-tuned image classifier.
3. Optional · [DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193) — Maxime Oquab et al. · paper · Advanced · Examine how curated data and self-supervision affect transfer across vision tasks.

## 11. Vision & multimodal learning

Explain how an image and text become comparable vectors.

1. **★ Required** · [Vision Language Models Explained](https://huggingface.co/blog/vlms) — Merve Noyan and Edward Beeching · Hugging Face · docs · Beginner · Trace the path from image features to generated text and try the inference example.
2. Optional · [Stanford CS25: Transformers United V6 I From Language Models to Native Multimodal Intelligence](https://www.youtube.com/watch?v=NDdc39KYqDU) — Stanford · video · Advanced · Compare multimodal architectures and how they fuse information.
3. Optional · [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) — Haotian Liu et al. · paper · Advanced · Study how visual features are connected to a language model during instruction tuning.

## 12. Probabilistic generative models

Compare how a VAE and a GAN learn to generate images.

1. **★ Required** · [Lec 14. Generative Models: Basics](https://www.youtube.com/watch?v=hJlrAHqGOS8) — MIT OpenCourseWare · video · Beginner · Compare the main families of generative models.
2. Optional · [DCGAN tutorial](https://docs.pytorch.org/tutorials/beginner/dcgan_faces_tutorial.html) — PyTorch · Nathan Inkawhich · docs · Beginner · Train a generator and discriminator and inspect sample images as training progresses.

## 13. Diffusion & flow matching

Draw the training target and sampling path for each method.

1. **★ Required** · [MIT 6.S184: Flow Matching and Diffusion Models - Lecture 01 - Flow and Diffusion Models (2026)](https://www.youtube.com/watch?v=9eJQQVrUUoI) — Peter Holderrieth · video · Beginner · Start with the lecture’s visual explanation of probability paths.
2. **★ Required** · [2D Flow Matching](https://github.com/facebookresearch/flow_matching/blob/main/examples/2d_flow_matching.ipynb) — Meta FAIR · repo · Advanced · Run the two-dimensional example and plot how the learned flow transports samples.
3. Optional · [Flow matching and diffusion](https://diffusion.csail.mit.edu/2026/docs/lecture_notes.pdf) — MIT 6.S184 · course · Advanced · Use the equations for flow matching and diffusion to interpret the notebook.

## 14. Transformer architecture research

Compare attention variants at a fixed memory budget.

1. **★ Required** · [Attention in transformers, step-by-step](https://www.3blue1brown.com/lessons/attention/) — 3Blue1Brown · video · Beginner · Follow queries, keys and values through a single attention head.
2. **★ Required** · [Coding attention mechanisms](https://github.com/rasbt/LLMs-from-scratch/blob/main/ch03/01_main-chapter-code/ch03.ipynb) — Sebastian Raschka · repo · Advanced · Implement attention step by step, then add masking and multiple heads.
3. Optional · [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) — Andrej Karpathy · video · Advanced · Combine attention, embeddings and the training loop in a working language model.
4. Optional · [Scaled dot product attention](https://docs.pytorch.org/tutorials/intermediate/scaled_dot_product_attention_tutorial.html) — PyTorch · docs · Advanced · Fused implementations → hardware dependence and causal attention

## 15. Language model pretraining

Choose model size and token count under a fixed compute budget.

1. **★ Required** · [The FineWeb datasets](https://arxiv.org/pdf/2406.17557) — Penedo et al. · paper · Advanced · PDF · Data processing through filtering ablations
2. **★ Required** · [Stanford CS336 Language Modeling from Scratch | Spring 2026 | Lecture 11:  Scaling Laws](https://www.youtube.com/watch?v=vTfEyOyzV9E) — Stanford · video · Advanced · Fit a scaling law and check what can be inferred from small runs.
3. Optional · [llm.c FineWeb data preparation](https://github.com/karpathy/llm.c/blob/master/dev/data/fineweb.py) — Andrej Karpathy · repo · Advanced · Read the tokenization and sharding code before preparing a small pretraining sample.
4. Optional · [Training Compute-Optimal Large Language Models](https://arxiv.org/pdf/2203.15556) — Hoffmann et al. · paper · Advanced · PDF · §2–4, compute allocation through Chinchilla

## 16. Reinforcement learning

Compute a discounted return and explain how DQN updates an action value.

1. **★ Required** · [The reinforcement learning framework](https://huggingface.co/learn/deep-rl-course/en/unit1/rl-framework) — Hugging Face · course · Beginner · Identify states, actions and rewards in an example environment.
2. **★ Required** · [Deep Q-learning](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html) — PyTorch · docs · Advanced · Replay memory → DQN algorithm → training loop
3. Optional · [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) — John Schulman et al. · paper · Advanced · Compare the clipped objective with the original policy gradient update.

## 17. Post-training & alignment

Choose an alignment method for ranked pairs versus verifiable tasks.

1. **★ Required** · [Stanford CS336 Language Modeling from Scratch | Spring 2025 | Lecture 15: Alignment - SFT/RLHF](https://www.youtube.com/watch?v=Dfu7vC9jo4w) — Stanford · video · Beginner · Compare supervised fine-tuning with learning from human preferences.
2. Optional · [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290) — Rafael Rafailov et al. · paper · Advanced · Follow the derivation from preference pairs to a direct training objective.
3. Optional · [GRPO](https://huggingface.co/docs/trl/grpo_trainer) — Hugging Face TRL · docs · Advanced · Compare the group-relative objective with direct preference training.
4. Optional · [Alignment and reasoning](https://github.com/stanford-cs336/assignment5-alignment) — Stanford CS336 · repo · Advanced · Open the assignment PDF · Supervised fine-tuning through reinforcement learning

## 18. Interpretability & robustness

Distinguish a predictive probe from a causal intervention.

1. **★ Required** · [The Story of Mech Interp](https://www.youtube.com/watch?v=kkfLHmujzO8) — Neel Nanda · video · Beginner · Learn what a circuit is and what evidence would support a proposed interpretation.
2. Optional · [How to use and interpret activation patching](https://arxiv.org/pdf/2404.15255) — Heimersheim and Nanda · paper · Advanced · PDF · Introduction → worked interventions and interpretation pitfalls
3. Optional · [Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html) — Templeton et al. · Anthropic · paper · Advanced · Review how learned features are identified and tested through interventions.

## 19. Paper reading & prior work

State a paper’s claim, supporting evidence and weakest assumption.

1. **★ Required** · [Career Advice and Reading Research Papers](https://www.youtube.com/watch?v=733m6qBH-jI) — Andrew Ng · Stanford CS230 · video · Beginner · Use the paper selection and reading strategy to plan a first pass through a new field.
2. Optional · [How to Read a Paper](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf) — S. Keshav · paper · Beginner · PDF · First pass → third pass, then the literature survey

## 20. Reproduction & replication

Run one experiment twice and record the data version, parameters and metric differences.

1. **★ Required** · [Reproducibility](https://docs.pytorch.org/docs/2.15/notes/randomness.html) — PyTorch · docs · Beginner · Control random seeds and identify operations that can still produce different results.
2. **★ Required** · [Tracking experiments](https://mlflow.org/docs/latest/ml/getting-started/quickstart/) — MLflow · docs · Beginner · Steps 1–5 · Set up tracking, train, inspect a run and log metadata
3. Optional · [Best practices for ML experimentation](https://arxiv.org/pdf/2511.21354) — Umberto Michelucci et al. · paper · Advanced · PDF · Read the experimental design and reporting recommendations

## 21. Research questions & data design

Define the population, collection process and likely sampling bias.

1. **★ Required** · [Datasheets for Datasets](https://arxiv.org/pdf/1803.09010) — Gebru et al. · paper · Beginner · Use the questions on collection, consent and intended use before gathering examples.
2. Optional · [Dataset cards](https://huggingface.co/docs/hub/datasets-cards) — Hugging Face · docs · Beginner · What are dataset cards? → metadata and the creation guide
3. Optional · [DataComp: In search of the next generation of multimodal datasets](https://arxiv.org/abs/2304.14108) — Samir Yitzhak Gadre et al. · paper · Advanced · Compare dataset filtering strategies under a fixed training budget.

## 22. Controlled experiments & analysis

Choose a paired test and identify the independent sampling unit.

1. **★ Required** · [A/B Testing](https://inferentialthinking.com/chapters/12/1/ab-testing/index.html) — UC Berkeley · Data 8 · course · Beginner · Shuffle group labels to test whether an observed difference could arise by chance.
2. **★ Required** · [Permutation tests](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html) — SciPy · docs · Advanced · Permutation types → paired tests and worked examples
3. Optional · [Bootstrap confidence intervals](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html) — SciPy · docs · Advanced · Parameters → examples, including paired samples

## 23. Scientific writing, peer review & release

Write one defensible claim with its uncertainty and limitations.

1. **★ Required** · [Paper checklist](https://neurips.cc/public/guides/PaperChecklist) — NeurIPS · docs · Beginner · Check that the paper supports its claims and reports the experimental setup.
2. Optional · [Model cards](https://huggingface.co/docs/hub/en/model-cards) — Hugging Face · docs · Beginner · Document a model’s intended uses, evaluation results and limitations before release.
3. Optional · [Reviewer guidelines](https://neurips.cc/Conferences/2026/ReviewerGuidelines) — NeurIPS 2026 · docs · Advanced · General guidelines · Quality → clarity → significance → originality

# Hardware & Chips

## 1. Circuits, semiconductors & CMOS

Draw a CMOS inverter and explain why its output changes with the input.

1. **★ Required** · [Digital Design & Comp. Arch.: Lecture1: Introduction: Fundamentals, Transistors, Gates (Spring 2026)](https://www.youtube.com/watch?v=M2rdcGH53k4) — Onur Mutlu Lectures · video · Beginner · Follow how transistors switch before tracing a complete CMOS gate.
2. Optional · [CMOS](https://computationstructures.org/notes/cmos/notes.html) — MIT · Computation Structures · course · Beginner · Trace how complementary transistor networks implement a logic gate.

## 2. Binary arithmetic & numerical formats

Encode a negative integer and show a floating-point rounding error.

1. **★ Required** · [Number representation](https://notes.cs61c.org/content/number-rep) — Berkeley CS61C · course · Beginner · Number representation · Digital data → two’s complement
2. Optional · [Tensor Attributes: Data types](https://docs.pytorch.org/docs/2.15/tensor_attributes.html) — PyTorch · docs · Beginner · Compare the widths and formats of integer, floating-point and reduced-precision tensors.
3. Optional · [Floating point and IEEE 754](https://docs.nvidia.com/cuda/floating-point/index.html) — NVIDIA · docs · Advanced · §2.1–2.3 · Formats, operations and fused multiply-add

## 3. Combinational logic

Build an adder from a truth table and verify every input.

1. **★ Required** · [Combinational logic](https://notes.cs61c.org/content/sds-combinational-logic) — Berkeley CS61C · course · Beginner · Common logic gates → designing combinational logic
2. **★ Required** · [Project 2: Boolean Arithmetic](https://www.nand2tetris.org/project02) — Nisan and Schocken · Nand2Tetris · course · Beginner · Build a half adder, full adder and arithmetic logic unit from simpler components.

## 4. Sequential logic & timing

Calculate setup slack and draw a register timing diagram.

1. **★ Required** · [Sequential logic](https://computationstructures.org/notes/sequential_logic/notes.html) — MIT · Computation Structures · course · Beginner · Trace how registers hold state and why inputs must be stable around a clock edge.
2. Optional · [Digital Design & Comp. Arch: L6: Timing & Verification (Spring 2026)](https://www.youtube.com/watch?v=smY30P4inhk) — Onur Mutlu Lectures · video · Advanced · Check setup and hold constraints on a clocked path.

## 5. C and C++ for systems

Trace a memory allocation and find a dangling pointer.

1. **★ Required** · [CS50 Fall 2025 - Lecture 4 - Memory (live, unedited)](https://www.youtube.com/watch?v=aQFbviJheVE) — CS50 · video · Beginner · Work through pointer arithmetic, allocation and freeing memory.
2. Optional · [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — Clang developers · docs · Beginner · Compile a small program with the sanitizer and read its memory lifetime report.

## 6. CPU architecture & RISC-V

Trace a load instruction from fetch to register writeback.

1. **★ Required** · [CPU datapath & RISC-V](https://notes.cs61c.org/content/datapath/) — Berkeley CS61C · course · Beginner · Datapath · Instruction decoding through single-cycle control
2. Optional · [The Sodor Processor Collection](https://github.com/ucb-bar/riscv-sodor) — UC Berkeley · UCB-BAR · repo · Advanced · Compare single-cycle and pipelined implementations of the same RISC-V instruction set.

## 7. Memory hierarchy & operating systems

Trace a memory access through page translation and cache lookup.

1. **★ Required** · [The memory hierarchy](https://computationstructures.org/lectures/caches/caches.html) — MIT · Computation Structures · course · Beginner · Trace a sequence of addresses through a cache and identify hits and misses.
2. Optional · [Virtual memory and paging](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf) — OSTEP · course · Advanced · Trace virtual addresses through a page table after studying cache behavior.

## 8. Parallel architecture

Identify a race and explain where synchronization belongs.

1. **★ Required** · [Introduction to Parallel Computing Tutorial](https://hpc.llnl.gov/documentation/tutorials/introduction-parallel-computing-tutorial) — Lawrence Livermore National Laboratory · docs · Beginner · Compare shared memory and message passing, then estimate the limit on speedup.
2. Optional · [Concurrency and threads](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) — OSTEP · course · Advanced · Concurrency · Thread creation through shared-data races

## 9. Performance measurement

Predict a kernel’s bottleneck and compare with measured throughput.

1. **★ Required** · [PyTorch Benchmark](https://docs.pytorch.org/tutorials/recipes/recipes/benchmark.html) — PyTorch · docs · Beginner · Measure a small operation with warmup and synchronization before comparing timings.
2. **★ Required** · [Rooflines](https://jax-ml.github.io/scaling-book/roofline/) — How to Scale Your Model · course · Advanced · Where does the time go? → visualizing rooflines and worked examples
3. Optional · [How to Profile TPU Programs](https://jax-ml.github.io/scaling-book/profiling/) — Jacob Austin et al. · How to Scale Your Model · course · Advanced · Read a TPU trace to distinguish idle time from computation and communication.

## 10. GPU architecture

Explain why a larger block can reduce occupancy.

1. **★ Required** · [How a GPU Really Works: Intro to CUDA, From an iPhone to an H100](https://www.youtube.com/watch?v=Nn5XlSwVlOw) — Vizuara · video · Beginner · Follow a workload through the GPU before reading the CUDA execution model.
2. Optional · [CUDA programming model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html) — NVIDIA · docs · Beginner · §1.2.1–1.2.3 · Hardware, thread blocks, warps and GPU memory
3. Optional · [Hopper tuning guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html) — NVIDIA · docs · Advanced · Connect occupancy, memory transfers and scheduling to the limits of Hopper hardware.

## 11. CUDA programming

Launch vector addition and handle the last partial block.

1. **★ Required** · [Introduction to CUDA C++](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/intro-to-cuda-cpp.html) — NVIDIA · docs · Beginner · §2.1.1–2.1.3 · Compilation, launching kernels and memory
2. **★ Required** · [CUDA vector addition](https://github.com/NVIDIA/cuda-samples/blob/master/cpp/0_Introduction/vectorAdd/vectorAdd.cu) — NVIDIA · repo · Beginner · Trace memory allocation, kernel launch and result checking in a single CUDA file.
3. Optional · [Writing SIMT kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html) — NVIDIA · docs · Advanced · Map threads to blocks and reason about divergent control flow.

## 12. GPU memory & kernel tuning

Measure the effect of reordering memory accesses.

1. **★ Required** · [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) — NVIDIA · docs · Beginner · Memory optimizations · Coalesced access through shared memory
2. Optional · [Profiling guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) — Nsight Compute · docs · Advanced · Sections and rules → memory workload analysis
3. Optional · [Asynchronous Data Copies](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/async-copies.html) — NVIDIA · docs · Advanced · Study how asynchronous copies overlap data movement with computation.

## 13. Matrix multiplication & attention kernels

Explain which memory transfers tiled attention eliminates.

1. **★ Required** · [Matrix multiplication guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html) — NVIDIA · docs · Beginner · Math and memory limits → tile and wave quantization
2. **★ Required** · [FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning](https://arxiv.org/abs/2307.08691) — Tri Dao · paper · Advanced · Compare work partitioning and memory traffic across attention kernels.
3. Optional · [Fused attention](https://triton-lang.org/main/getting-started/tutorials/06-fused-attention.html) — Triton · docs · Advanced · Trace how each tiled block loads data and updates attention scores.
4. Optional · [FlashAttention-4](https://arxiv.org/pdf/2603.05451) — Ted Zadouri et al. · paper · Advanced · PDF · Introduction → algorithm and kernel pipeline design

## 14. Compilers & Triton

Write a masked Triton kernel and check boundary sizes.

1. **★ Required** · [Written tutorials](https://triton-lang.org/main/getting-started/tutorials/) — Triton · docs · Beginner · Implement vector addition and fused softmax before writing a reduction kernel.
2. Optional · [Layer normalization](https://triton-lang.org/main/getting-started/tutorials/05-layer-norm.html) — Triton contributors · docs · Advanced · Follow how a normalization kernel uses program IDs, masks and reduction blocks.
3. Optional · [MLIR Toy tutorial](https://mlir.llvm.org/docs/Tutorials/Toy/) — LLVM · docs · Advanced · Ch. 1–3 · AST through high-level transformations

## 15. Quantization & edge inference

Measure accuracy and latency before and after INT8 conversion.

1. **★ Required** · [Quantization concepts](https://huggingface.co/docs/transformers/en/quantization/concept_guide) — Hugging Face · docs · Beginner · Work through the mapping between floating-point values and low-bit integers.
2. Optional · [Model quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html) — ONNX Runtime · docs · Beginner · Quantization overview → static, dynamic and debugging
3. Optional · [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978) — Ji Lin et al. · paper · Advanced · Study how activation statistics guide weight quantization and affect accuracy.

## 16. Distributed training systems

Estimate memory saved by sharding optimizer state across workers.

1. **★ Required** · [Getting Started with Distributed Data Parallel](https://docs.pytorch.org/tutorials/intermediate/ddp_tutorial.html) — PyTorch · docs · Beginner · Run a training job with one process per device and synchronized gradients.
2. **★ Required** · [Collective operations](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/collectives.html) — NVIDIA NCCL · docs · Advanced · AllReduce → ReduceScatter
3. Optional · [Fully sharded training](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) — PyTorch · docs · Advanced · Compare parameter sharding with the replicated model you trained earlier.
4. Optional · [Assignment 2: Systems](https://github.com/stanford-cs336/assignment2-systems) — Stanford CS336 · repo · Advanced · Benchmark distributed training and measure the overhead of gradient synchronization.

## 17. Verilog & SystemVerilog

Simulate a counter with synchronous reset and enable.

1. **★ Required** · [Modules, Controls, and Interfaces](https://systemverilog.dev/3.html) — SystemVerilog.dev · docs · Beginner · Write a parameterized module and contrast combinational and clocked logic.
2. **★ Required** · [Verilog reference problems](https://hdlbits.01xz.net/wiki/Problem_sets) — HDLBits · docs · Beginner · Verilog Language → Circuits, combinational and sequential

## 18. RTL design & interfaces

Draw a timing trace that holds data stable under backpressure.

1. **★ Required** · [Ready/valid interface design](https://fpgacpu.ca/fpga/handshake.html) — Charles Eric LaForest · docs · Beginner · Interfaces → avoiding loops, deadlocks and livelocks
2. Optional · [Building a skid buffer for AXI processing](https://zipcpu.com/blog/2019/05/22/skidbuffer.html) — ZipCPU · Dan Gisselquist · docs · Advanced · Trace valid and ready signals when downstream logic stalls.

## 19. Design verification

Catch a signed overflow with a reference model and an assertion.

1. **★ Required** · [Example C++ Execution](https://verilator.org/guide/latest/example_cc.html) — Verilator project · docs · Beginner · Compile a small design and drive it from a C++ simulation harness.
2. Optional · [Testbenches](https://docs.cocotb.org/en/v2.0.0/writing_testbenches.html) — cocotb 2.0 · docs · Beginner · Add clock, reset and corner-case checks to the testbench.
3. Optional · [Formal verification](https://symbiyosys.readthedocs.io/en/latest/) — SymbiYosys · docs · Advanced · Getting started → first formal proof

## 20. AI accelerator architecture

Map a matrix product onto an array and estimate data reuse.

1. **★ Required** · [Systolic Arrays and TPU](https://www.youtube.com/watch?v=txnudN7zLb4) — Yifan&GPU · video · Beginner · Trace matrix operations through a systolic array.
2. Optional · [Gemmini architecture and software](https://github.com/ucb-bar/gemmini) — UC Berkeley · repo · Advanced · README · Architecture → scratchpad and execute controller
3. Optional · [TPU v4: An Optically Reconfigurable Supercomputer for Machine Learning with Hardware Support for Embeddings](https://arxiv.org/abs/2304.01433) — Norman P. Jouppi et al. · paper · Advanced · Relate accelerator interconnect choices to workload performance and utilization.

## 21. FPGA prototyping

Explain a timing report and compare LUT usage for two designs.

1. **★ Choose one** · [How to Install Vivado & Create Your First FPGA Project | 100 Days of FPGA](https://www.youtube.com/watch?v=W8k0cfSOFbs) — The Hardware Developer · video · Beginner · Create a first Vivado project and inspect its synthesis output.
2. **★ Choose one** · [Getting started with F4PGA](https://f4pga.readthedocs.io/en/latest/getting-started.html) — F4PGA contributors · docs · Beginner · For supported boards, use this open toolchain instead of Vivado to build and load a bitstream.

## 22. ASIC design & physical layout

Follow one RTL block through synthesis, placement and routing.

1. **★ Required** · [Newcomers: Your first OpenLane design](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html) — OpenLane contributors · docs · Beginner · Run the example multiplier through the physical design flow and inspect the outputs.
2. Optional · [SkyWater SKY130 PDK documentation](https://skywater-pdk.readthedocs.io/en/main/) — SkyWater · docs · Advanced · Process design rules → layer definitions

## 23. Timing, signoff & hardware research

Find a negative slack value in a timing report and identify the failing path.

1. **★ Required** · [Static Timing Analysis Fundamentals Full Course — Setup, Hold, Skew & SDC (Complete)](https://www.youtube.com/watch?v=za2o93ldrVQ) — vlsideepdive · video · Beginner · Use a timing diagram to distinguish setup violations from hold violations.
2. **★ Required** · [Timing analysis examples](https://openroad.readthedocs.io/en/latest/main/openroad/sta/doc/Examples.html) — OpenSTA · docs · Advanced · Timing analysis using SDF → multiple modes and scenes
3. Optional · [Gate Resizer](https://openroad.readthedocs.io/en/latest/main/openroad/rsz/README.html) — OpenROAD project · docs · Advanced · Compare setup and hold repair options and inspect the effect on slack.
4. Optional · [Benchmark documentation](https://docs.mlcommons.org/inference/) — MLPerf Inference · docs · Advanced · Overview → pick one workload and read its performance and accuracy requirements

# Sales

## 1. Sales from first contact to follow-up

Start with a backpack you own. Ask a friend about their last trip, show one useful feature and ask for a decision. Write down what they did at each step and where you guessed.

1. **★ Required** · [Steps in the personal selling process](https://openstax.org/books/principles-marketing/pages/15-3-steps-in-the-personal-selling-process) — OpenStax · textbook · Beginner · Draw the steps from memory and add one observable buyer action to each.
2. Optional · [Inbound sales certification](https://academy.hubspot.com/courses/inbound-sales) — HubSpot Academy · video course · Beginner · Use the Identify, Connect, Explore and Advise lessons for extra practice. Free account required.
3. Optional · [Drivers of sales performance](https://link.springer.com/article/10.1007/s11747-010-0211-8) — Verbeke, Dietz & Verwaal · research · Advanced · Read the abstract for evidence on product knowledge and adaptability. Full text may require access.

<details><summary>Check your work</summary>

Can your friend name the problem and the feature that helps? “I sent the price” is your action. “They asked for the warranty” is buyer evidence.

</details>

## 2. How buyers decide

Interview someone about their last purchase. Ask what changed, which alternatives they considered and what nearly stopped them. Read your summary back and correct one assumption.

1. **★ Required** · [The consumer purchasing decision process](https://openstax.org/books/principles-marketing/pages/3-3-the-consumer-purchasing-decision-process) — OpenStax · textbook · Beginner · Map a recent purchase from need recognition through the experience after buying.
2. Optional · [Ethical issues in personal selling](https://openstax.org/books/principles-marketing/pages/15-7-ethical-issues-in-personal-selling-and-sales-promotion) — OpenStax · textbook · Beginner · Find a situation where a seller should advise against purchasing.

<details><summary>Check your work</summary>

A useful note includes a trigger, an alternative and a concern in the buyer’s own words. Label any motive they did not confirm as a guess.

</details>

## 3. Customer segments & targeting

Compare a bakery taking orders by chat with one that sells only in store. Pick a group for a photo service. List five prospects and one public observation per business. Mark each unverified need as a guess.

1. **★ Required** · [Market segmentation and consumer markets](https://openstax.org/books/principles-marketing/pages/5-1-market-segmentation-and-consumer-markets) — OpenStax · textbook · Beginner · Compare buying behavior with demographic categories. Choose a distinction that changes your pitch.

<details><summary>Check your work</summary>

An online menu without photos is observable. Lost orders are a hypothesis. Give one reason to exclude a shop even if you could reach it.

</details>

## 4. Positioning & value propositions

Pitch the same headphones to a commuter and a remote tutor. Give each a different reason to choose them over their current pair. Ask the listener to repeat the benefit and the trade-off.

1. **★ Required** · [Product positioning](https://openstax.org/books/principles-marketing/pages/5-6-product-positioning) — OpenStax · textbook · Beginner · Compare two alternatives on the two attributes your buyer actually values.
2. Optional · [The Value Proposition Canvas](https://www.strategyzer.com/library/the-value-proposition-canvas) — Strategyzer · canvas · Beginner · Use the diagram to match one customer problem to a specific offer. Sketch your own copy.

<details><summary>Check your work</summary>

For commuting, demonstrate comfort or noise isolation. For tutoring, play back a microphone sample. Let the buyer describe the difference.

</details>

## 5. Prospecting & cold calls

Role-play a call with a bakery owner. Try “I saw your new wedding menu. Can I ask how you show designs to customers?” Repeat with a rushed buyer. End politely if they decline.

1. **★ Required** · [Cold calling scripts and examples](https://www.salesforce.com/blog/sales/cold-calling-scripts/) — Salesforce · guide · Beginner · Rewrite one opener in your own words. Practice the first reply without a script.

<details><summary>Check your work</summary>

Your first sentence should explain why you chose this business. A clear refusal ends the call. Rehearse a brief thank-you without a second pitch.

</details>

## 6. Outreach & marketing experiments

Draft a post showing a searchable cake catalog and a 50-word direct message offering a sample. Test both with willing readers. Ask what they would do next. Revise the least clear line.

1. **★ Required** · [How to write a sales email](https://blog.hubspot.com/sales/how-to-write-a-sales-email) — HubSpot · guide · Beginner · Draft an observation, a reason to care and a single request.
2. Optional · [Cold email calls to action](https://www.gong.io/blog/this-surprising-cold-email-cta-will-help-you-book-a-lot-more-meetings) — Gong · guide · Beginner · Compare asking for interest with asking for time. Treat the vendor data as a hypothesis for your audience.
3. Optional · [Measuring advertising effectiveness](https://openstax.org/books/principles-marketing/pages/14-3-the-use-of-metrics-to-measure-advertising-campaign-effectiveness) — OpenStax · textbook · Beginner · Pick a metric tied to qualified enquiries and explain why views alone can mislead.

<details><summary>Check your work</summary>

Count replies that express a need or ask a relevant question. Compare replies per message within the same channel. A post view and a delivered message have different denominators.

</details>

## 7. Active listening

Ask a partner about a frustrating purchase. Listen without offering a fix. Say “It sounds like the delay mattered more than the price. Did I get that right?” Repeat until they confirm.

1. **★ Required** · [Listening for mutual gain](https://www.pon.harvard.edu/daily/negotiation-skills-daily/listening-skills-for-maximum-success/) — Harvard Program on Negotiation · guide · Beginner · Practice paraphrasing, inquiry and acknowledgment in the same conversation.
2. Optional · [A first discovery call that went badly](https://www.reddit.com/r/Sales_Professionals/comments/1slkjqh/just_bombed_my_first_call_how_do_i_get_better_at/) — Reddit · Sales Professionals · discussion · Beginner · Read the discussion as peer experience. Pick one suggestion to test in a mock call.

<details><summary>Check your work</summary>

Did the speaker correct you? Quote the correction and show how it changed your next question. A leading question that invites only agreement is weak evidence.

</details>

## 8. Discovery interviews

A bakery replies slowly. Ask “What happened on the last custom order?” If the owner was waiting for a baker, explain why better photos will not fix it. Write the next question you would ask.

1. **★ Required** · [How to talk to users](https://www.ycombinator.com/blog/startup-school-week-1-recap-kevin-hale-and-eric-migicovsky/) — Y Combinator · guide · Beginner · Read Eric Migicovsky’s section. Replace a hypothetical buying question with a question about past behavior.
2. Optional · [The PULL Quickstart Guide](https://thephysicsofstartups.substack.com/p/the-pull-quickstart-guide) — Rob Snyder · Substack · guide · Beginner · Find the discovery section. Identify the event that made a change worth considering.

<details><summary>Check your work</summary>

Try asking “What happened while you waited for confirmation?” Find out how often this happens before estimating lost orders.

</details>

## 9. Qualification & priorities

Review three buyers. One has a deadline and budget, one has no recurring problem, one needs a partner’s approval. Choose a next step and write the missing evidence for each.

1. **★ Required** · [Guide to sales qualification](https://blog.hubspot.com/sales/ultimate-guide-to-sales-qualification) — HubSpot · guide · Intermediate · Pick questions that reveal need, authority and timing without making the conversation feel like a form.

<details><summary>Check your work</summary>

A deadline and budget justify checking fit. Pause the case without recurring need unless a one-off outcome matters. Invite the partner to review the sample with permission.

</details>

## 10. Pitching & live demos

Demo a catalog in 90 seconds. Let the owner find a flavour without help. Record where they hesitate and remove one unnecessary step. End by asking what would prevent adoption.

1. **★ Required** · [How to create a product demo](https://trailhead.salesforce.com/content/learn/modules/product-demos-quick-look/how-to-create-a-product-demo) — Salesforce Trailhead · guide · Intermediate · Plan the story around a task the buyer already performs. Use the lesson text without signing in.

<details><summary>Check your work</summary>

The owner should complete the task unaided. If you guided every click, repeat with a new flavour and stay silent.

</details>

## 11. Pricing & proposals

Five hours at ₹400 plus ₹500 travel costs ₹2,500. Quote ₹3,000 for ten photos. Work out the surplus before overhead and what happens if editing takes two extra hours. Rewrite the revision terms.

1. **★ Required** · [Pricing strategies](https://stripe.com/resources/more/strategy-of-pricing) — Stripe · guide · Intermediate · Compare cost-based and value-based pricing. Explain how each could change the same quote.
2. Optional · [Pricing strategies for new products](https://openstax.org/books/principles-marketing/pages/12-4-pricing-strategies-for-new-products) — OpenStax · textbook · Intermediate · Decide when a low introductory price could set the wrong expectation.

<details><summary>Check your work</summary>

₹3,000 minus ₹2,500 leaves ₹500 before overhead. Two extra hours add ₹800, leaving a ₹300 shortfall. Specify included revisions and agree on extra fees before doing more work.

</details>

## 12. Handling objections

Have a partner say “Too expensive” with a hidden reason such as cash flow, a competing offer or uncertain value. Ask one neutral question before answering. Replay the exchange with a different reason.

1. **★ Required** · [Common objections and responses](https://blog.hubspot.com/sales/handling-common-sales-objections) — HubSpot · guide · Intermediate · Choose one objection and write a response that gives the buyer room to disagree.
2. Optional · [Jeremy Miner on “I need to think about it”](https://threadreaderapp.com/thread/1812661786254233969.html) — X via Thread Reader · thread · Intermediate · Read the July 15, 2024 X thread. Rewrite a defensive response as an invitation to clarify.
3. Optional · [Sales role-play exercises](https://blog.hubspot.com/sales/sales-negotiation-role-play-exercises) — HubSpot · guide · Intermediate · Swap buyer and seller roles. Ask the observer to quote the exact line that changed the conversation.

<details><summary>Check your work</summary>

Try “What are you comparing it with?” Address the specific concern, then ask whether anything remains unresolved. A firm no ends the discussion.

</details>

## 13. Negotiation & trade-offs

A client has ₹2,400 for a ₹3,000 package. Recalculate delivery cost for a smaller shoot. Offer two feasible scopes and explain when you would walk away.

1. **★ Required** · [BATNA and sources of bargaining power](https://www.pon.harvard.edu/daily/batna/negotiation-skills-three-sources-of-power-at-the-bargaining-table/) — Harvard Program on Negotiation · guide · Intermediate · Write down your best alternative to a negotiated agreement and estimate the buyer’s alternative.
2. Optional · [Making concessions in negotiation](https://www.pon.harvard.edu/daily/negotiation-skills-daily/negotiating-for-greater-equity-and-diversity-in-the-workplace-nb/) — Harvard Program on Negotiation · guide · Intermediate · Practice linking a change in price to a change in scope or delivery flexibility.

<details><summary>Check your work</summary>

At four hours plus ₹500 travel, cost is ₹2,100. At five hours it is ₹2,500. The ₹2,400 budget only works for the shorter option if overhead and required profit fit the remaining ₹300.

</details>

## 14. Closing & follow-up

Ask “Does this scope work for you?” Branch into yes, no and partner approval. Write a four-line recap for the last case with a decision owner, an open issue and an agreed follow-up date.

1. **★ Required** · [Sales closing techniques](https://blog.hubspot.com/sales/how-to-close) — HubSpot · guide · Intermediate · Choose a direct question and a summary close. Remove any pressure based on invented deadlines.
2. Optional · [Business email templates](https://blog.hubspot.com/sales/sales-email-templates-to-get-and-keep-buyers-attention) — HubSpot · guide · Intermediate · Adapt a follow-up to the buyer’s own words and delete every unsupported claim.

<details><summary>Check your work</summary>

A useful recap names the decision, what is still open, who owns it and when to reconnect. For a clear no, acknowledge it and stop.

</details>

## 15. Delivery, retention & referrals

Hand off the photo folder and observe the first product search. If the staff struggle, fix the handoff. If they succeed, ask whether they would introduce you to another shop with the same need.

1. **★ Required** · [Customer onboarding](https://blog.hubspot.com/service/customer-onboarding) — HubSpot · guide · Intermediate · Design a welcome message, a first successful task and a check-in question.

<details><summary>Check your work</summary>

A downloaded folder is delivery. A staff member finding the correct photo unaided is evidence of use. Ask for feedback before requesting an introduction.

</details>

## 16. Pipeline & win-loss analysis

For 40 contacts, 10 replies, 5 calls, 3 proposals and 1 win, compute each conversion rate. Interview a lost buyer before blaming price. Design one change and choose a metric to check it.

1. **★ Required** · [Stages of a sales pipeline](https://www.salesforce.com/sales/pipeline/stages/) — Salesforce · guide · Advanced · Build a tracker with stage, buyer evidence, next action and owner. Remove stale opportunities from the forecast.
2. Optional · [Win-loss interview questions](https://blog.hubspot.com/sales/questions-to-ask-win-loss-review) — HubSpot · guide · Advanced · Select two neutral questions and distinguish a competitor win from no decision.

<details><summary>Check your work</summary>

Replies per contact = 25%. Calls per reply = 50%. Proposals per call = 60%. Wins per proposal ≈ 33.3%. Overall wins per contact = 2.5%. These counts alone cannot tell you why buyers left.

</details>

## 17. Complex B2B deals

A store manager likes your service but head office buys for 12 branches. Map the buyer roles and write a separate proof point for each. Ask who can veto the rollout and what they need to see.

1. **★ Required** · [Buyers and buying situations in B2B markets](https://openstax.org/books/principles-marketing/pages/4-2-buyers-and-buying-situations-in-a-b2b-market) — OpenStax · textbook · Advanced · Identify the buying center and explain how a repeat purchase differs from a first purchase.
2. Optional · [MEDDPICC questions answered](https://meddicc.com/faqs) — MEDDICC · guide · Advanced · Apply metrics, decision criteria and champion checks to one large opportunity. Mark missing facts as unknown.

<details><summary>Check your work</summary>

Name the user, spending authority and possible blocker. A friendly contact is a potential champion only when they actively help move the decision forward.

</details>

## 18. Selling an AI pilot

Test a support assistant on 20 fictional tickets. Compare manual replies with reviewed drafts for time, errors and cost. Agree on limits before testing. Show one failure and recommend rollout, revision or stopping based on the evidence.

1. **★ Required** · [Generative AI at Work](https://arxiv.org/abs/2304.11771) — Brynjolfsson, Li & Raymond · paper · Advanced · Read the abstract and introduction. Explain why results from one support setting cannot guarantee a buyer’s savings.

<details><summary>Check your work</summary>

Report errors as counts out of 20 and include human review time. With 20 cases, a single error changes the rate by 5 percentage points. Explain what still needs testing before a wider rollout.

</details>
