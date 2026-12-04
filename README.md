Shared Python Study Guides — Group Content System
Team: Angelo Bustamante and Bryan
Repository: GitHub Repository
Live Hosted System: Python Study Guides
Peer Review Issues: GitHub Issues
Portfolio Articles:
Angelo: Portfolio
Bryan: Portfolio
Status: Hosted Demo & Improve Stage — Live prototype deployed with five source-cited Python 3.13 study guides and verified retrieval checks.

1. Problem, Reader, and Bounded Scope
Students learning introductory Python often save explanations across separate bookmarks, messages, and personal chats. This makes useful material difficult for study partners to find, verify, and improve. This educational content publishing system turns approved Python documentation into a shared collection of short, source-cited study guides.
Primary Reader: An introductory programming student who needs a clear explanation, a runnable example, and a direct citation to verify the information before using or sharing it.
Contributors & Reviewers: Angelo Bustamante and Bryan, who take turns drafting, testing, and reviewing content.
Research Question: How can a small team use approved Python documentation and a bounded retrieval-and-review workflow to produce accurate, source-cited study guides that students can inspect, reuse, and improve?
Bounded Scope: Covers Python lists, tuples, sets, and dictionaries using selected sections from the official Python 3.13 tutorial. The hosted demo contains five reviewed study guides. It excludes social media feeds, private course materials, student records, graded assignment answers, and questions outside the approved collection.
Each guide includes a question or title, a short explanation, a runnable Python example with its expected output, a direct link to the cited Python 3.13 documentation section, author and reviewer attribution, and a review status.

2. Permitted Sources and Source Records
Source
Use
Permission / Access Rule
Python 3.13 Tutorial: Data Structures
Initial educational corpus (lists, tuples, sets, and dictionaries)
Public documentation under the PSF Documentation License. Retain the required license and copyright attribution, and link directly to the pinned version.
Team-Written Examples & Explanations
Original study guide explanations and runnable code snippets
Include only material authored for this project. Record the author and reviewer.
Research References (Section 4)
Architecture and retrieval decisions
Linked and paraphrased for system design only; excluded from the user-facing study corpus.

Public access alone does not qualify a source for ingestion. Classmates' work, LMS content, private messages, and unlicensed third-party tutorials are excluded. The demo uses Python 3.13 URLs so that links do not drift silently. Automated content hashing to detect upstream documentation changes remains unfinished (see Section 8).

3. Source-to-Transform-to-Reviewable-Output Workflow
Step
Planned Workflow
Implemented in Hosted Demo
Reviewable Evidence
1. Extract
Manually select allowed sections and record metadata and hashes.
Selected sections from Python 3.13 Data Structures (such as More on Lists) using pinned version URLs.
Source URLs in study guide citations (automated content hashing is pending).
2. Clean & Split
Remove navigation, split content into 200–400-word chunks, and remove duplicates.
Distilled each scoped topic into a focused, single-concept study guide with an original code example.
Five structured study guides in the hosted collection.
3. Index & Retrieve
Embed chunks or match queries; return the top evidence or reject out-of-scope queries.
Phrase-expanded keyword retrieval matches beginner phrasing to approved guides and returns an insufficient-evidence notice for unmatched queries.
Retrieval benchmark (7/7 passes compared with 3/7 for exact keyword search).
4. Draft
Ground generated content in retrieved passages with citations.
Curated, source-grounded guides with explicit claim-to-source links. Live LLM synthesis is deferred to avoid unverified hallucinations.
Published guide text, runnable code, and expected output.
5. Review & Publish
Have an independent teammate check claims, citations, and code before publishing.
Teammates verify source alignment, Python code execution, and live deployment rendering.
Documented QA and peer-review records in Sections 6–7.


4. Research and Architecture Decision Record
References reviewed during system design:
R1 — Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: Grounds responses in external passages rather than relying only on model memory, although retrieval does not guarantee correctness.
R2 — Sentence Transformers: Semantic Search: Maps queries and passages into dense vectors so that learner phrasing can match technical terms.
R3 — Microsoft GraphRAG Documentation: Extracts entities and relationship graphs for multi-hop synthesis across large corpora, but adds extraction and maintenance overhead.
Retrieval Approaches Compared
Dimension
Option A: GraphRAG
Option B: Dense Vector RAG
Option C: Phrase-Expanded Keyword Search (Selected)
Mechanism
Entity and relationship extraction with graph traversal
Dense embeddings, cosine similarity, and LLM drafting
Curated synonyms and action phrases mapped to source-cited guides
Best Fit
Multi-hop, cross-document synthesis
Medium-to-large corpora with varied phrasing
Small, high-precision educational collections (5–20 guides)
Main Weakness
High extraction and maintenance costs; graph errors can mislead retrieval
Requires embedding and LLM infrastructure; fluent drafts can still contain inaccurate information
Relies on curated phrase mappings; unrecognized wording triggers a fallback
Decision
Rejected / Deferred
Deferred after empirical baseline check
Selected for Hosted Demo

Key Bounded Decisions
D1 — Reject GraphRAG and Defer Dense Vector Embeddings: Because our bounded scope covers five focused introductory guides rather than cross-document synthesis, graph extraction would add unnecessary failure points. During Build, we tested exact keyword matching against phrase-expanded keyword search across seven beginner queries. Expanded search scored 7/7, up from 3/7, addressing the beginner vocabulary gap without requiring a vector database or LLM API dependencies.
D2 — Require Human Verification Over Automated Drafting: Fluent LLM output cannot verify its own code accuracy. Every guide's code snippet and documentation link is human-checked before publication.
D3 — Reconsideration Rule: Reintroduce dense vector retrieval or graph links only if the corpus expands beyond 25 guides or evaluation shows that at least 3 out of 10 learner queries require cross-section synthesis that phrase-expanded search cannot handle.

5. Checkable User Stories and Ownership
ID
User Story
Owner
Reviewer
Verification Status
S1
As a contributor, I can add a permitted Python 3.13 section so teammates can trace its content.
Angelo
Bryan
Verified — Python 3.13 links are attached; automated content hashing remains unfinished.
S2
As a learner, I can search using natural action phrasing and inspect a cited guide or receive an insufficient-evidence notice.
Bryan
Angelo
Verified — add one object retrieves Append one item; out-of-scope queries return insufficient evidence.
S3
As a reviewer, I can check claims, citations, and code output before trusting a guide.
Angelo
Bryan
Verified — The source claim and Python execution were checked for G-001 and on the live deployment.
S4
As a teammate, I can view the shared collection, run retrieval checks, and trace peer-review changes.
Bryan
Angelo
Verified — The hosted app provides retrieval checks and source citations.


6. End-to-End Trace & Build Verification Checks
Permitted Source-to-Output Trace (G-001)
Reader & Problem: A beginner wants to add an item to the end of a Python list without knowing the method name append.
Query: The reader searches for add one object in the hosted demo.
Retrieval & Output: Phrase-expanded search matches add one object to the Append one item guide, which provides:
Explanation: Use the list's append method to add one item to its end.
Runnable Example:

topics = ["lists"]

topics.append("dictionaries")

print(topics)

# Expected: ['lists', 'dictionaries']

Verifiable Citation: A direct link to Python 3.13 More on Lists (list.append(x)).
How a Reader Decides Whether to Use It: The reader can run the three-line snippet to confirm that the output is ['lists', 'dictionaries'] and click the Python 3.13 citation to verify the behavior of list.append(x). However, a careful reader should pause before relying on the system for unlisted edge cases because automated source-hash checking is still pending and coverage is limited to five prewritten guides.
Build Retrieval & QA Checks
Retrieval Benchmark (Exact Keyword vs. Phrase-Expanded Search): Tested using the same seven beginner test cases.
Exact keyword search passed 3/7 tests. It failed when beginners used action phrases such as add one object instead of append.
Phrase-expanded search passed 7/7 tests.
Code Execution Check: Executed the G-001 list snippet (topics.append("dictionaries")), confirming that the actual output, ['lists', 'dictionaries'], matches the expected output.
Live QA Check: Angelo opened the hosted deployment, ran Compare retrieval checks to confirm that all seven expanded-search passes rendered properly, verified that the production page loaded, and followed the citation link to Python 3.13 More on Lists.

7. Improve Stage — Peer Review Issues, Changes, and Retests
Peer Review Issue #1 — Add More Study Guides
GitHub Issue: Issue #4 — Add More Study Guides
Feedback / Issue Raised: The reviewer suggested adding more Python study guide topics to expand the available learning materials.
Change Made: Added additional Python study guide topics. The collection currently contains five reviewed guides, with further expansion remaining unfinished.
Retest Result: Checked the website to make sure the new guides appeared correctly and could be accessed.
Retest Date: December 1, 2026.
Peer Review Issue #2 — Improve Search Functionality
GitHub Issue: Issue #5 — Improve Search Functionality
Feedback / Issue Raised: The reviewer suggested improving the search feature so it could better understand different ways of asking the same question.
Change Made: Updated the search functionality to help users find relevant Python study guides more easily.
Retest Result: Tested the search feature with different keywords and questions to make sure it returned relevant results.
Retest Date: December 1, 2026.

8. What Remains Unfinished
Automated Source Content Hashing: Guides link to pinned Python 3.13 URLs, but SHA-256 content hashes are not yet stored or checked automatically to flag upstream documentation changes.
Corpus Expansion: The collection currently covers five reviewed guides across lists, tuples, sets, and dictionaries, rather than all ten planned sections.
Live LLM Synthesis & Dense Vector Index: Deferred per Decision D1. The system retrieves human-reviewed guides rather than generating live answers from arbitrary new pages.
In-App Review State Machine: Workflow states (draft → needs review → approved) are enforced through GitHub PRs and issues rather than a database-backed web login interface.

9. Contributions, Help Received, and Limitations
Individual Contributions
Angelo Bustamante: Coordinated the repository structure and architecture decisions; deployed the standalone hosted web application; implemented and benchmarked phrase-expanded retrieval (7/7 compared with 3/7); ran live QA checks; and verified Python 3.13 citations.
Bryan: Conducted the G-001 source-to-output walkthrough and Python code execution check; audited documentation version and hash gaps; and reviewed evaluation criteria and user stories S2 and S4.
Help Received
AI Assistance: ChatGPT assisted with initial Plan-stage scaffolding, research summaries, and drafting Build and page text. Both teammates independently verified all Python 3.13 citations, executed code examples, and audited the live deployment.
Peer Review Feedback: The feedback highlighted that the website is well organized and easy to use. It provides Python study guides with explanations, code examples, and links to official documentation. The search feature was also considered useful because it helps students find information more easily. Suggested improvements included adding more study guides and making the search feature better at understanding different questions.
System Limitations
The system only answers questions covered by the five prewritten Python 3.13 guides. Unrecognized phrasing triggers an insufficient-evidence notice.
The evaluation covers seven targeted test cases and does not generalize to broader Python libraries or other programming languages.
