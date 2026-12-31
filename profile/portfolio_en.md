---
layout: portfolio
title: "Portfolio"
permalink: /profile/portfolio_en.html
description: "Software, papers, awards and presentations by Ryo Kanbayashi (ryo_grid)."
---

back to [Profile](https://ryogrid.net/profile/index_en.html)

- Table of Content
{:toc}

# Portfolio
### Awards and Prizes

#### Japan Science & Engineering Challenge (JSEC) 2003 Excellence Award
- November 2003
    
#### 70th National Convention of Information Processing Society of Japan, Award for Excellence
- March 2008

#### Dean's Award, Department of Computer Science, Graduate School of Systems and Information Engineering, University of Tsukuba
- March 2010

### Contest

- **(Excellence Award)**
    **Ryo Kanbayashi**
    
    "Realization of Grid Technology for Anyone",
    
    Japan Science & Engineering Challenge, JSEC2003.
    
    Research: [Collatz's Anti-Example@home Project](https://github.com/ryogrid/collatz-s-anti-example-home)
    
- **Ryo Kanbayashi**  
    "Realization of Grid Technology for Anyone", Intel ISEF 2004, May 2004.
    
    Intel ISEF 2004, May 2004.
    

### Patents

- **Ryo Kanbayashi**, Tsuyoshi Hashimoto, Applicant:Fujitsu Limited
    "Computer System, Processing Method and Job Processing Program", [Patent-6446989](https://www.j-platpat.inpit.go.jp/c1800/PU/JP-6446989/8045132A840F35810E93B3FFB515B4661BB13749778EFB053B67470F89F2868F/15/en)
    

### Books

- **Ryo Kanbayashi**.
    "SBM Data Mining I Challenged",
    
    "Social Bookmarking Continues to Evolve? From the Discussion of Social Bookmarking Study Group", Journal of Information Processing Society of Japan, Vol.19, No.2, pp.191-194.
    
- "Twitter Communication Bible", "Chapter 5.4: Twiter-related Web Services."
    My own service, [Hiramaitter](http://ryogrid.net/idea/top), was introduced.
    
    Hiramaitter: A Web service that takes the form of a Twitter bot and uses Twitter's reply function to collect and distribute ideas.
    
- "Netrunner", March 2007 issue, "Search for Three-Star NetWarbys."
    My own service, [YougakuTube](http://www.outdex.net/diary/archives/2006/12/yougakutubeyoutube.shtml), was featured in the article.
    
    YougakuTube: A web service that aggregates and presents music videos of Billboard ranked songs from Youtube (Western music version of CDTube)
    

### International Journals

- **Ryo Kanbayashi**, Mitsuhisa Sato
    "A distributed architecture of Sensing Web for sharing open sensor nodes", Future Generation Computer Systems, Volume 27
    
    Future Generation Computer Systems, Volume 27, Issue 5, May 2011, Pages 643-648
    

### International Conferences

- **Ryo Kanbayashi**, Mitsuhisa Sato, "A Distributed Architecture of Sensing Web for sharing open sensor nodes
    "A Distributed Architecture of Sensing Web for Sharing Open Sensor Nodes", Grid and Pervasive Computing
    
    Grid and Pervasive Computing 2009 (GPC 2009)
    
- Takayuki Banzai, Hitoshi Koizumi, **Ryo Kanbayashi**, Takayuki Imada, Toshihiro Hanawa and Mitsuhisa Sato, "D-Cloud: Design of Design of Open Sensor Nodes for Sharing
    "D-Cloud: Design of a Software Testing Environment for Reliable Distributed Systems Using Cloud Computing Technology"
    
    10th IEEE/ACM International Sym-
    posium on Cluster, Cloud and Grid Computing (CCGRID2010) Workshop on
    Second International Symposium on Cloud Computing (Cloud 2010), pp. 631-636, 2010.
    

### Research Group

- **Ryo Kanbayashi**, Mitsuhisa Sato
    
    "A Wide-Area Distributed Architecture for Sensing Web Sharing Open Sensors",
    
    2008, Saga Summer Workshop on Parallel/Distributed/Cooperative Processing
    (SWoPP Saga 2008),2008-HPC-116, pp. 229-234.
    
- **Paper received the Best Paper Award**
    
    **Ryo Kanbayashi**, Mihisa Sato
    
    "Fault Tolerance Evaluation Environment for Distributed Systems Using Virtual Machines", 70th National Convention of Information Processing Society of Japan.
    
    The 70th National Convention of Information Processing Society of Japan, March 2008, pp. 181-182.
    
- **Ryo Kanbayashi**, Takayuki Sakanishi, Hitoshi Koizumi, and Mitsuhisa Sato
    
    "A Study of Large Scale Test Farm Using Cloud Environment", 7th Dependable System Workshop
    
    The 7th Dependable System Workshop (DSW'09summer), ISSN 1341-870X, pp. 161-166.
    
- Takayuki Sakanishi, Hitoshi Koizumi, **Ryo Kanbayashi**, Mitsuhisa Sato
    
    "A Study of Cloud Computing System Providing Program Testing Environment",
    
    Sendai Summer Workshop on Parallel/Distributed/Cooperative Processing (SWoPP Sendai 2009), 2009-OS-112, No. 19.
    

### Other Presentations (POSTER, etc.)

- **Ryo Kanbayashi**, Yoshihiro Nakajima, Mitsuhisa Sato
    
    "Implementation of TOFU-G: A Framework for Building Volunteer-Based Distributed Computing Environments
    Implementation and Performance Evaluation of TOFU-G,"
    
    Symposium on Advanced Computing Infrastructure Systems, (SACSIS 2006), May 2006.
    
- **Ryo Kanbayashi**
  
    "My challenge on SBM data mining", 1st SBM Research Symposium, (SACSIS 2006), May 2006.
    
    [The 1st SBM Workshop](http://toremoro.tea-nifty.com/tomos_hotline/2008/06/sbm_0921.html), July 12, 2008.  
    - [Presentation slides](http://es.slideshare.net/rawwell/sbm-presentation)

### Television Appearances
- June 23, 2013, BS Asahi, "Fujitsu Special: Pioneering the Future! The Challenge of Young Scientists II".
    As an alumnus of JSEC (Japan Science and Engineering Challenge) (winner in 2003) & ISEF (International Science and Engineering Fair) (dispatched in 2004), I am currently working at Fujitsu Ltd. He gave encouragement to the high school students by sharing his current work (engaged in software research and development of the supercomputer K computer at Fujitsu Limited).
    - [Video (Digest of TV broadcast)](http://www.youtube.com/watch?v=1ekbgyGrMLs)

### Developed software (private development and university research activities)

#### [goopg: an experimental PostgreSQL-compatible database server in Go](https://github.com/ryogrid/goopg) 2026-Present
A database server written in Go that aims to behave like PostgreSQL 18. The implementation is driven entirely by coding agents, as a study of whether agents can build and evolve a complex stateful system while PostgreSQL itself serves as the reference for correctness.  
　It speaks PostgreSQL's wire protocol and uses PostgreSQL 18 compatible on-disk formats for heap pages and WAL. Major subsystems include MVCC, B-tree indexes, a cost-based planner, crash recovery, PL/pgSQL, and streaming and logical replication, which also work between goopg and PostgreSQL. Unlike PostgreSQL's multi-process model, it runs as a single process with goroutines.  
　Compatibility is tracked by porting PostgreSQL's own test suites and running them against goopg. It is a research project for x86-64 Linux, many features are still partial, and it is not intended for production use.

- [GitHub repository](https://github.com/ryogrid/goopg)

#### [tetetennis: a 3D tennis game that runs in the browser](https://github.com/ryogrid/tetetennis) 2026-Present
A one-set singles tennis game against the CPU or, where online play is enabled, another person. The flight of the ball is simulated with drag and the Magnus effect, so flat, topspin, slice, drop and lob shots fly and bounce differently.  
　The game logic (physics, scoring and CPU player) is written in MoonBit and compiled to JavaScript, and the rendering and sound layer uses JavaScript with Three.js. The court, players and spectators are generated in code, without model files.  
　It can be played with a keyboard, a gamepad or touch controls, and can be installed as a PWA that also works offline. Online matches connect two browsers directly with WebRTC.

- [Demo](https://ryogrid.github.io/tetetennis/)
- [GitHub repository](https://github.com/ryogrid/tetetennis)

#### [JomoDB_Zeta: an embedded transactional key-value store in C++23, with formal proofs in Lean 4](https://github.com/ryogrid/JomoDB_Zeta) 2026-Present
An embedded on-disk key-value store built on a concurrent B-link tree, for x86-64 Linux and AArch64 macOS. Reads use MVCC snapshots, writes use strict two-phase locking with deadlock detection, and ARIES-style write-ahead logging with fuzzy checkpoints provides crash recovery. A streaming API handles values too large to hold in memory.  
　The repository also contains a port of the implementation to Lean 4, and Lean proofs about a model of the design. They cover isolation (write skew and read skew are the only ways a committed execution can fail to be serializable) and recovery (what is recovered matches what was committed in the valid part of the log).

- [GitHub repository](https://github.com/ryogrid/JomoDB_Zeta)

#### [simplepg: a port of the PostgreSQL core from C to Zig](https://github.com/ryogrid/simplepg) 2026-Present
A reimplementation in Zig of a subset of the PostgreSQL 19.0 server core, including the postmaster, planner, executor and storage manager. It runs as a multithreaded single process on x86-64 Linux.  
　For the features it supports, the wire protocol, WAL format and page format are compatible with PostgreSQL, and the standard psql and pgbench can be used with it. It covers basic queries and DDL, B-tree indexes, READ COMMITTED isolation and crash recovery. Replication, backup and asynchronous I/O are out of scope.  
　simplepg is a derivative work of PostgreSQL and is released under the PostgreSQL License.

- [GitHub repository](https://github.com/ryogrid/simplepg)

#### [JomoDB_rattle: a port of the JomoDB key-value store to rattle, with machine-checked contracts](https://github.com/ryogrid/JomoDB_rattle) 2026-Present
A port of [JomoDB](https://github.com/ryogrid/JomoDB), my embedded key-value store in C++23, to the rattle programming language. It keeps the B-link tree, the No-Wait two-phase locking and the write-ahead log of the original, and database files are interchangeable between the two implementations.  
　The code carries contracts on its public API and internal components, and the verified build succeeds only when all of them are proved (with proofs in AnTT). They cover, for example, the absence of overflows and out-of-bounds access, the lock grant rule, and which system calls the program can make. The repository also states what is not proved, such as the bytes that reach the disk and physical durability.

- [GitHub repository](https://github.com/ryogrid/JomoDB_rattle)

#### [SimpleDB_Blood: a port of the teaching RDBMS SimpleDB from Java to Blood](https://github.com/ryogrid/SimpleDB_Blood) 2026-Present
A port of [SimpleDB](http://www.cs.bc.edu/~sciore/simpledb/) 3.4, the teaching RDBMS by Edward Sciore from "Database Design and Implementation", from Java to the Blood programming language.  
　It covers the whole engine: buffer pool, transactions with locking and recovery, catalog, SQL parser, planners, hash and B-tree indexes, and the embedded and network client interfaces with a server. Database files are compatible with the Java version in both directions.  
　In addition to unit tests, it has model checking of transactions and recovery, and tests that stop the engine at every write to a simulated disk and restart it.

- [GitHub repository](https://github.com/ryogrid/SimpleDB_Blood)

#### [dyigo: a Go compiler written in Rust with an LLVM backend](https://github.com/ryogrid/dyigo) 2026-Present
A compiler for Go 1.27 that generates code through LLVM 18. It aims to produce faster programs than the official compiler (gc), in exchange for longer compile times. The only target is x86-64 Linux.  
　The project is derived from the official Go distribution. The type checker and the goroutine scheduler are ported to Rust, the memory allocator and garbage collector are Go's own code, and the standard library is compiled from the official sources with small adaptations.  
　It also supports cgo, Go modules and profile-guided optimization. It is checked against the official Go tests, and the repository contains benchmark comparisons with gc. It is not affiliated with Google or the Go project.

- [GitHub repository](https://github.com/ryogrid/dyigo)

#### [gooos: an experimental x86_64 operating system in Go (TinyGo) and assembly](https://github.com/ryogrid/gooos) 2026
An operating system that explores how far Go can go as a kernel language, with assembly used only where the CPU requires it.  
　The kernel has its own preemptive thread scheduler, virtual memory, an in-memory file system, an ELF loader and system calls, and it runs user processes in Ring 3 on multiple CPUs. It also has a TCP/IP stack on top of a driver for the Intel e1000 network card.  
　User programs are written in Go as well. They include a shell with pipes, redirection and background jobs, a vi-like text editor, a small C interpreter, a DHCP client and wget. It is run in QEMU.

- [GitHub repository](https://github.com/ryogrid/gooos)

#### [deepwiki-with-muse: a self-hosted DeepWiki-like documentation generator driven by Muse](https://github.com/ryogrid/deepwiki-with-muse) 2026-Present
A tool that generates a tree of Markdown wiki pages from a GitHub repository, modeled on [DeepWiki](https://deepwiki.com). The pages include architecture overviews, explanations of each module and Mermaid diagrams, and they can be read directly on GitHub.  
　A driver written in Python scans the repository and controls the process, and the writing itself is done by subagents of the AI agent Muse. The two are connected by a simple protocol: the driver writes out task files and stops, Muse carries them out, and the driver checks the results and continues.  
　After the target repository changes, only the affected pages are updated. Links, page structure and the syntax of the Mermaid diagrams can be checked automatically. Wikis can be generated in English or Japanese.

- [GitHub repository](https://github.com/ryogrid/deepwiki-with-muse)

#### [tpch-like-q6-direct: computing TPC-H Q6 directly in C with OpenMP, BLAS and AVX-512](https://github.com/ryogrid/tpch-like-q6-direct) 2026-Present
Benchmark programs in C that compute the result of TPC-H query 6 directly, without a database, to explore columnar and vectorized execution.  
　There are three versions: a single OpenMP loop, one that filters rows and then uses the BLAS dot product (DDOT), and a tuned one with a filter written in AVX-512. In the measurements in the repository (scale factor 10, 4 threads), the tuned version cut the median time from 48.6 ms for the DDOT version to 10.6 ms.  
　The repository also contains a data generator that follows the random number method of the official dbgen tool, measurements of the same query on PostgreSQL, and a report on what did and did not help in the tuning. The documents are in Japanese.

- [GitHub repository](https://github.com/ryogrid/tpch-like-q6-direct)
- [Tuning report (in Japanese)](https://github.com/ryogrid/tpch-like-q6-direct/blob/master/OPTIMIZED_DEDICATED.md)
- [Measurements on PostgreSQL (in Japanese)](https://github.com/ryogrid/tpch-like-q6-direct/blob/master/PG_Q6.md)

#### [nporkerd: an online multiplayer Texas Hold'em game for the browser](https://github.com/ryogrid/nporkerd) 2026-Present
A no-limit Texas Hold'em game with play-money chips for 2 to 9 players. You open a table, share the link and play live with friends.  
　The backend runs entirely on Convex, which provides the database, server functions, realtime updates, timers and hosting. The frontend is a single-page app written in TypeScript with React. The poker rules, such as hand evaluation and side pots, are a separate engine that does not depend on Convex.  
　The deck is shuffled on the server, and hidden cards are never sent to other players before the showdown. Accounts need no email or password: the browser creates a key pair, and login is a signed challenge. The interface is available in English and Japanese.

- [Demo](https://merry-butterfly-152.convex.site/)
- [GitHub repository](https://github.com/ryogrid/nporkerd)

#### [HaskDB: a small relational database (RDBMS) in Haskell, compatible with PostgreSQL's wire protocol](https://github.com/ryogrid/HaskDB) 2026-Present
A teaching-scale RDBMS written in Haskell that puts readability first and prefers classical algorithms.  
　It has page-based heap storage, a buffer pool, B+-tree indexes, write-ahead logging with ARIES-style crash recovery, strict two-phase locking with deadlock detection, and a planner with three join algorithms. It implements a subset of PostgreSQL's wire protocol, so psql and pgbench can connect to it.  
　A TLA+ model of the locking design was also checked for small configurations. It confirmed REPEATABLE READ in the ANSI sense, where phantoms are possible.

- [GitHub repository](https://github.com/ryogrid/HaskDB)

#### [create_pg_super_document: an AI-powered documentation generator for PostgreSQL codebase](https://github.com/ryogrid/create_pg_super_document) 2025-Present
A project that generates documentation for all symbols in the PostgreSQL codebase, then utilizes these symbol documents to create high-quality documentation for functionalities, components, and other elements using AI agents.  
　The project provides scripts for generating symbol documentation and includes the generated data in multiple formats (Markdown files, DuckDB database files, JSON files, CSV files, etc.). Symbol definition and reference indices are built from the PostgreSQL source tree using GNU GLOBAL (gtags), and the resulting data is imported and refined into DuckDB. The implementation language is Python.  
　Documentation generation is orchestrated through a multi-agent approach using Claude Code, with specialized subagents handling architecture analysis, detailed documentation, and integration optimization. An MCP (Model Context Protocol) server provides programmatic access to PostgreSQL symbol information, enabling AI agents to retrieve source code, symbol overviews, and reference relationships.  
　The generated documents include comprehensive technical guides, quick reference materials, and API documentation, with automatic cross-referencing and GitHub location links.

- [GitHub repository](https://github.com/ryogrid/create_pg_super_document)
- [Generated Documentation Site](https://ryogrid.github.io/create_pg_super_document/)

#### [camera-file-bin: a QR code-based file transfer PoC](https://github.com/ryogrid/camera-file-bin) 2025-Present
A Proof of Concept (PoC) for transferring files by continuously displaying QR code images in a browser and capturing them with a smartphone camera for reconstruction.  
　The application provides both sender and receiver functionality in a single Single Page Application (SPA), with tab switching to toggle between functions. Files are split into shards and displayed as QR codes at 5 FPS, with 40% redundancy allowing file reconstruction even if some frames are missed (recoverable with 60% of shards).  
　The implementation uses React and TypeScript for the frontend, with qrcode.react for QR code generation and html5-qrcode for reading. Custom file splitting and redundancy logic ensures reliable transfer across the visual medium. Vite is used as the build tool.

- [Demo](https://ryogrid.github.io/camera-file-bin/)
- [GitHub repository](https://github.com/ryogrid/camera-file-bin)

#### [gtags-mcp: an MCP server for GNU GLOBAL integration with AI coding agents](https://github.com/ryogrid/gtags-mcp) 2025-Present
An MCP (Model Context Protocol) server that provides AI coding agents like Claude Code with powerful codebase analysis capabilities using GNU GLOBAL (gtags). The implementation language is JavaScript (Node.js).  
　The server enables AI agents to search for symbol definitions, references, and perform pattern matching across large codebases with high performance. Key features include symbol definition lookup, reference finding, symbol completion with prefix matching, and pattern search using grep-like functionality. The gtags database is automatically updated periodically to keep results current.  
　Built-in analysis prompts guide AI agents on effective usage, including systematic approaches for codebase exploration, function analysis, and refactoring impact analysis. The package is published on npm as @ryogrid/gtags-mcp and can be easily integrated with Claude Code or other MCP-compatible agents.

- [GitHub repository](https://github.com/ryogrid/gtags-mcp)
- [NPM Package](https://www.npmjs.com/package/@ryogrid/gtags-mcp)

#### [web-photo-frame: a modern web-based digital photo frame application](https://github.com/ryogrid/web-photo-frame) 2025-Present
A modern web-based digital photo frame application built with React and Express. Features lazy loading, automatic thumbnail generation, memory-optimized image handling, and both slideshow and gallery viewing modes with automatic retry mechanisms for reliable performance.  
　The frontend is implemented with React 18 and TypeScript using Vite, with Tailwind CSS and Radix UI components for modern, accessible design. The backend uses Express.js with Sharp for high-quality thumbnail generation and HTTP caching with ETags, Last-Modified, and Cache-Control headers.  
　Performance optimizations include concurrent request control (maximum 10 simultaneous image requests), persistent thumbnail caching, automatic ObjectURL cleanup to prevent memory leaks, and HTTP/2 ready optimization. The application supports organizing images into sets with automatic metadata JSON caching.

- [GitHub repository](https://github.com/ryogrid/web-photo-frame)

#### [tpcc_like_with_pgbench: a simplified TPC-C benchmark for PostgreSQL](https://github.com/ryogrid/tpcc_like_with_pgbench) 2025-Present
A simplified version of the TPC-C benchmark using pgbench custom scripts for finding enhancement needed points of pgbench's custom script feature.  
　The project includes schema and data loader scripts, benchmark transaction scripts (New Order, Payment, Delivery, Stock Level), and utilities to estimate tpmC. The implementation uses PLpgSQL for database logic and shell scripts for orchestration.  
　A one-click script (run.sh) handles both initialization and benchmark execution, making it easy to run performance tests against PostgreSQL databases.

- [GitHub repository](https://github.com/ryogrid/tpcc_like_with_pgbench)

#### [csv2graph-go-wasm: a WebAssembly scatter plot generator from CSV files](https://github.com/ryogrid/csv2graph-go-wasm) 2024-Present
A web application that generates interactive scatter plots from CSV files using Go language and WebAssembly (WASM).  
　The core drawing logic is implemented in Go with the fogleman/gg library for graph rendering, compiled to WebAssembly for browser execution. The frontend uses HTML, CSS, and vanilla JavaScript. Users can customize graph title, image size, data filtering by X-axis maximum value, data thinning (plot every N points), and X-axis value range mapping.  
　The application supports both automatic X-axis generation from row numbers and manual X-axis from CSV's first column. Generated graphs can be downloaded as PNG files. A Rust/WASM version is also available in a separate branch.

- [Demo](https://csv2graph-go-wasm.vercel.app)
- [GitHub repository](https://github.com/ryogrid/csv2graph-go-wasm)

#### [anime-illust-image-searcher: an anime illustration image search application using ML techniques](https://github.com/ryogrid/anime-illust-image-searcher) 2024-Present
An anime style illustration specific image search application using machine learning techniques including ViT (Vision Transformer) Tagger, BM25, and Doc2Vec.  
　The search system works by generating latent semantic representation vectors using a ViT-based tagger (WD EVA02-Large Tagger v3) combined with Doc2Vec for embedding model training, and uses BM25 scoring in combination for search ranking. An internal re-ranking method is also implemented based on the assumption that users refine their queries based on search results.  
　Additional features include character image feature-based reranking using a quantized CCIP (Contrastive anime Character Image Pre-training) model, tag weight specification in queries (including exclusion and required tag marking), incremental index updating, search result exporting for external viewer tools, and slideshow functionality.  
　The implementation uses Python with PyTorch for tagging, Gensim for Doc2Vec, and StreamLit for the Web UI. Binary packages for Windows are available for use without a Python environment.

- [GitHub repository](https://github.com/ryogrid/anime-illust-image-searcher)

#### [bltree-go-for-embedding: a B-link tree library for DBMS projects](https://github.com/ryogrid/bltree-go-for-embedding) 2024-Present
A Go implementation of B-link tree container designed to be embedded in DBMS projects, forked from hmarui66/blink-tree-go.  
　The fork is customized for embedding into other projects by integrating the B-link tree's buffer manager with external buffer managers. If you want to use the B-link tree in your DBMS project, you can integrate your buffer manager by implementing the ParentBufMgr and ParentPage interfaces, allowing your buffer manager to handle memory management while the B-link tree treats it as storage with persistence.  
　Features include range scan support, configurable page sizes (specified in bits, e.g., 12 bits = 4096 bytes), and thread-safe operations. The library is used in the SamehadaDB project as the B-tree index implementation.

- [GitHub repository](https://github.com/ryogrid/bltree-go-for-embedding)
- [Usage Example in SamehadaDB](https://github.com/ryogrid/SamehadaDB/tree/master/lib/container/btree)

#### [NostrP2P: a pure P2P distributed microblogging system that allows machines inside NAT to participate](https://github.com/ryogrid/nostrp2p) 2024-Present
The system design of existing distributed microblogs (SNS), which consists of a relatively small number of servers, forces server operators to bear the burden of money and operational work in the form of volunteers. Considering that this may become an issue for system continuity, we are considering a design that allows all users to operate the server relatively easily, and that works together as one microblog. I implemented it. The implementation languages ​​are Go language (server) and dart language (client).  
　When using it as a microblog, you access the server you set up with a client implemented in the form of a browser app or native app. In this respect, the design includes a server-client configuration. Communicate with the server using REST I/F. It uses a protocol that is roughly the same as the [Nostr protocol](https://github.com/nostr-protocol/nips) except that the servers cooperate on an overlay network, and the communication between the server and client is REST rather than Websocket.  
　The reason why the system is named NostrP2P is because, broadly speaking, NostrP2P is like a distributed relay server in Nostr in a single image. The reason for the design being based on the Nostr protocol is that it is relatively easy to implement, the Nostr ecosystem can be used, and we thought it might be interesting to work with a system based on the Nostr protocol. 　
　For client development, we adopted Flutter (dart as the language). The implementation was done by forking the Nostr client [uchijo/flustr](https://github.com/uchijo/flustr) , rewriting it for NostrP2P, and enhancing it. Thanks to uchijo, the developer of flustr.  
　In NostrP2P, it is necessary to build a NAT-transparent overlay network so that machines inside the NAT can participate, but this uses [weaveworks/mesh](https://github.com/weaveworks/mesh) and does not use [ryogrid/gossip-overlay](https://github.com/ryogrid/gossip-overlay), a wrapper that I developed myself.  
　This is because we have determined that in NostrP2P, due to the characteristics of the application, it is acceptable for some messages to be lost or the order of arrival to be changed, and there is no need to adopt connection-based communication using gossip-overlay. Overhead of connection establishment is not small at gossip-overlay.  

- [Demo on trial network](https://gist.github.com/ryogrid/5080ff36b6786902d40bb4b91de0766e)  
- [Concept details](https://gist.github.com/ryogrid/fa2bfa284784c866ad88e3c38445752a)  
- [GitHub repository](https://github.com/ryogrid/nostrp2p)  
- [Notes during implementation(in Japanese)](https://zenn.dev/ryogrid/scraps/ff60eb3a393623)  

#### [gossip-overlay: a library for building a NAT-transparent overlay network based on gossip protocol](https://github.com/ryogrid/gossip-overlay) 2023-Present
I wanted to be able to build an overlay network that machines inside NAT can also participate in, so we developed a library based on the gossip protocol. The implementation language is Go language.  
　The above can be achieved by using [weaveworks/mesh](https://github.com/weaveworks/mesh) , but when looking at the overlay layer, the communication there is like UDP, and the transmitted data does not reach (the loss rate is although the cost was not expected to be very high), it was not guaranteed and the ordering was not guaranteed. Also, when I tried to use mesh lib, there was a lack of documentation, so I had to read the implementation and find out how to use it.  
　Therefore, I developed gossip-overlay which provides a reliable connection-based server-client I/F on top of overlay messaging, similar to TCP for IP. The I/F is also organized so that it can be used intuitively.  
　The SCTP protocol was adopted to build a reliable communication path, and the [pion/sctp](https://github.com/pion/sctp) library was used to implement it.  
　I implemented [gossip-port-forward](https://github.com/ryogrid/gossip-port-forward), a port forwarding tool, and distributed KVS [gord-overlay](https://github.com/ryogrid/gord-overlay), which operate on the overlay, as applications that also serve as tests for gossip-overlay . Both are implemented by incorporating gossip-overlay into existing software. We would like to thank the two developers of the original software. We would also like to thank the mesh lib developers.

- [GitHub repository](https://github.com/ryogrid/gossip-overlay)  
- [Notes during implementing gord-overlay(in Japanese)](https://zenn.dev/ryogrid/scraps/42d5c81e8604fd)

#### [SamehadaDB: a simple relational database (RDB)](https://github.com/ryogrid/SamehadaDB) 2021-present
After developing a distributed KVS, I became interested in the internal design and implementation of more widely used RDBs and decided to develop one myself.  
　Since a zero-based implementation would be difficult, I am developing my own implementation based on [BusTub](<https://github.com/cmu-db/bustub>), which is available as an educational implementation in the open courseware lectures at Carnegie Mellon University (CMU). The original implementation is in C++.  
　The original implementation was done in C++, but Go was chosen for the implementation because we wanted to implement it in a more modern language.  
　The porting of C++ to Go was done to some extent by the project [go-bustub](<https://github.com/brunocalza/go-bustub>), so the code is directly based on that project but these goals are different.  
　SamehadaDB is aimed to be a RDBMS implementation for newbies of RDBMS development.  
- [GitHub repository](https://github.com/ryogrid/SamehadaDB)
    
#### [FunnelKVS: a DHT-based distributed KVS in Rust](https://github.com/ryogrid/FunnelKVS/blob/master/ARCHITECTURE.md) 2020-present
　A distributed KVS (access interface is REST) was implemented as a subject for Rust language learning.  
　First, a simple simulator was developed in Python to verify whether the design (recognition) based on the Chord algorithm (protocol) adopted as the node lookup mechanism was correct before implementing the real system.  
　The simulator was then ported to the Rust language.  
　The reason for implementing both the simulator and the Rust language was that the simulator itself was designed so that internal method calls could be replaced with RPC calls, so that the simulator could be generally implemented in the real system. Finally, the method invocation part was replaced with RPC and a few other modifications were made to make the simulator work as a distributed KVS that operates with multiple processes. The performance was slow, taking about 30 ms even for a get query of small data in an environment with 20 nodes running on a single machine, probably because the inter-node communication was also implemented using REST. 
Howerver, we were able to confirm that at least 20 nodes can scale the overall throughput when querying multiple nodes in parallel.  
　The put data is designed to keep replicas on multiple nodes, and even if, for example, 5 out of 20 nodes are randomly selected to be taken down, the system will continue to operate normally and no data will be lost.  
　The data consistency is designed to provide generally strong consistency, but we believe that there may be cases where even result consistency cannot be guaranteed depending on access patterns.  
　The development work was done during the time allowed for research and development at the Oly Research Institute, where I work.  
- [GitHub repository](https://github.com/ryogrid/FunnelKVS)

#### [FX Trade Agents Learned by Deep Reinforcement Learning (DQN)](https://qiita.com/ryo_grid/items/1552d70eb2a8c15f6fd2) 2020
　As an example of applying deep learning to time series data, we created a model of a deep reinforcement learning (DQN) trading agent and tried to simulate automated FX trading.  
　As a result, we believe that we have developed a model (and its selection method) that may be of some practical use, but we have not yet verified the practicality of the model by using the agent we developed.  
- [github repository](https://github.com/ryogrid/fx_systrade/tree/thesis-based-dqn-trade-ryogird-special-qiita-2006)

#### [Attempts to Communicate Intention with a Consumer EEG Sensing Headset](https://qiita.com/ryo_grid/items/6e6028b02004455a48ff) 2020
　I attempted to see if brain wave headset (about 20,000 yen) at the level of consumer products could be used for intention communication, referring to papers as appropriate.  
　As a result, we failed to realize the form described in the papers we referred to, but we concluded that it was not impossible.  
　The development work was also done during the time allowed for research and development at the Oly Research Institute, where I work.  
- [github repository](https://github.com/ryogrid/MindWaveSoundOddballExperiment)

#### [2D and 3D game development with Unity](https://unityroom.com/users/lx7jtf3gvrybpua90swk) 2019
　Somehow I wanted to understand how software called computer games are constructed, so I made an homage to a 2D retro game called "Siege of the Fort" and a 3D version of "PONG".
- [Fort siege modoki ryo_grid special](https://unityroom.com/games/toride_modoki)
- [PONG-style 3D wall-hitting](https://unityroom.com/games/3dpongmodoki)

#### [Over-Nat-Lib: tool and library that allows P2P communication between PCs in different NATs to transfer files and connect pipes](https://qiita.com/ryo_grid/items/651486649f116700) 2019
　The aiortc library is used to establish a P2P SCTP communication channel after UDP hole-punching and over-NAT (using aiortc's WebRTC data channel establishment functionality).  
　Python was used for the implementation.  
　The communication channel is established and maintained by starting the included server locally, which is distributed as a pip module (onatlib), and the communication channel can be used for file and pipe transfers using the included tools.  
　In addition, the locally started server can listen to any port for communication, and socket communication can be performed on the established communication channel, even with tools other than those included in the package.  
　In order for two parties in different NATs to communicate in WebRTC, a signaling server and a STUN server are needed to mediate information between the two parties, but the former is hosted on its own server and the latter is provided by Google (hard-coded in aiortc).  
　Although it is mainly a tool for what it calls a library, it also provides a utility library for python to simplify communication with the other side using a local server.  
　Using this library, socket communication is possible without being aware of the existence of a local server.  
　For Windows platforms, the library is also available in a github repository packaged as an exe file for use without the Python environment (see the release page).  
　The development work was also done during the time allowed for research and development at the Oly Research Institute, where I work. 
 
- [Introduction of Over-NAT-Lib on English](https://qiita.com/ryo_grid/items/4ce5d45454887500e9c8)  
- [github repository](https://github.com/ryogrid/Over-NAT-Lib)

#### [Running a sample program for file transfer (P2P direct communication) over the data channel of aiortc, a Python WebRTC library](https://qiita.com/ryo_grid/items/74d2310aab3ed4f60584) 2019
　Establish SCTP communication channel via P2P after exceeding NAT by UDP hole punching.  
　We are currently designing and starting to implement a data transfer (file and pipe) program using aiortc.  
　We will host our own shared signaling server, and users will be able to transfer files over NAT and data over pipes (think of netcat) without the need for a Python environment, just by using the client software we distribute.  
- [aiortc's own fork with modifications to allow installation and use on Windows](https://github.com/ryogrid/aiortc-dc)
    
#### [Developing an Android remote desktop app for Windows operation with very low bandwidth that won't kill your packet even on a mobile connection](https://github.com/ryogrid/RemoteDesktopOneWindowForNovelGrame) 2018-present
　For specific applications, the FPS should be extremely low (about 1 FPS) and the voice quality should also be reduced to reduce data traffic, but we have not found any software that meets those requirements, so we are developing this software.  
　Both the server and Android application are developed in C#, with the Android side using the Xamarin framework.  
　There was almost no information on live encoding/decoding of media data on the Internet, and we struggled with the implementation, and we were able to compress continuous images using H264 (useful for low FPS image delivery as it allows differential compression) and audio compression using Opus (we first tried to implement it using AAC, but the processing latency was too large, so we decided to use Opus for the live encoding/decoding). (We first tried an AAC implementation, but the processing latency was too large to be useful for live delivery).  
　The amount of communication varies greatly depending on the difference in images (e.g., if there is no change in the contents of the PC screen display, the amount transferred will be very small), but the audio is about 400 Byte/s, and the images (on a PC with a resolution of 1920x1080 and a screen capture transferred at 1 FPS) vary from almost zero to about 160 KByte/s, and the image data was able to drop from almost zero to a fluctuating level of about 160 KByte/s.  
　Note that the maximum image data is the maximum when everything is rewritten, so we believe that 40 KByte/s on average would be sufficient for a novel game or other game play.  
　Mouse operation by tapping, long tapping, and dragging from the smartphone application side has already been implemented.  
　The development work was also done during the time allowed for research and development at the Oly Research Institute, where I work.  
　The following is a technical article I wrote to share my know-how.  
- [H264 live stream encode and decode on self-build Image streaming server (C#) and Android app (Xamarin.Forms)](https://qiita.com/ryo_grid/items/b79bc6873df056c31731)
- [Live AAC audio streaming with ffmpeg.exe and live docode with MediaCodec class of Android (Xamarin)](https://qiita.com/ryo_grid/items/804fd435d58b8704ea9e)

#### [Recognizing facial expressions with a webcam and moving a character in a browser app with Websocket](https://qiita.com/ryo_grid/items/29425eb80bae1049322d) 2018
　I wanted to make it work with a web app running locally, so I tailored a Python facial recognition program as a WebSocket server, using existing code as a reference, and moved a Live2D bishojo character in the web app using facial recognition.  
　I also created a similar face recognition WebSocket server as a Unity application.  
　The development work was done during the time allowed for research and development at the Oly Research Institute, where I work.  

#### [Bitcoin wallet mock-up in Scala](https://qiita.com/ryo_grid/items/25e22ca4027a2e420d93) 2018
I tried to write it as a way to learn Scala, but I stopped when I was satisfied with being able to join the network...
    
#### Study on implementation of noise reduction (voice enhancement) of voice data using various methods 2018
I wanted to use it in combination with WebRTC and tried to implement JS, but it didn't work out in the end.  
- [I tried to do noise reduction (voice enhancement) of voice data using Signal Subspace method (kernel PCA)](https://qiita.com/ryo_grid/items/6ae473d42595f7a8ff1b)
- [Talk about porting the MMSE-STSA method of speech enhancement and denoising to JS, but it doesn't work well one more step](https://qiita.com/ryo_grid/items/7e31449ddef5ab5681f7)

#### [Mastodon-like microblog hosting service UZOMUZO](http://uzomuzo.herokuapp.com/) 2017-present
　Mastodon-like microblog hosting service that allows anyone to create their own Mastodon-like chat rooms (instances) where they can chat with their hobbies and hometown friends, etc. The web framework is based on Ruby on Rails. This is a product of the Scrum-Up project. The Scrum-Up project is being developed by approximately three members.  

#### [Scrum-Up Project](https://scrum-up.github.io/) 2017-present
　A project to develop software by a group of volunteers, launched by Kambayashi in August 2017. Currently about 4 people are collaborating online to develop products.  

#### [kaomoji2vec](http://qiita.com/ryo_grid/items/0c18513ae42778248a9f) 2017
　Successfully handled emoticons in vector representation by word2vec of Nico Douga's comment corpus.
　The development work was also done during the time that is allowed to be allocated for research and development at the Oly Research Institute, where I work.
   
#### [Predicting the rise and fall of stock prices (Dow Jones Industrial Average) using the results of Twitter sentiment analysis and a set of technical indicators](https://qiita.com/ryo_grid/items/5a5ecc602186a3381c87) 2017-present
　I used the results of Twitter sentiment analysis (using calmness) and a set of technical indicators to forecast the rise and fall of stock prices (Dow Jones Industrial Average), obtaining 70% accuracy in predicting the closing price and 65% accuracy in predicting the opening price.  
　The implementation was done in Python, using the Xgboost library for regression with decision trees.  
　The development work was done during the time allowed for research and development at the ORIX Research Institute, where I work.  
    
#### [A Study of Forex System Trading](http://d.hatena.ne.jp/kanbayashi/archive?word=FX) 2015-present
　Implemented methods using classical moving average relationships, neural network (RNN) methods, logistic regression with various technical indicators as features (using xgboost), etc. We concluded that although it is not impossible to predict currency exchange rates, it is difficult to make a stable profit when commissions, including spreads, are present. However, he completed an algo that seemed to be able to win regularly and conducted actual operations for about half a month. Then, on the advice of an acquaintance, he created a program for a grid trading strategy and operated it temporarily.    
- [code (python, MQL)](https://github.com/ryogrid/fx_systrade)
    
#### [OpenAI Gym biped robot control and car mountain climbing control by reinforcement learning using Neuroevolution technique](http://qiita.com/ryo_grid/items/af60750659d1d7ffeef9) 2017
　NEAT (NeuroEvolution with Augment Topologires), a method of Neuroevolutioon that combines genetic algorithms and neural networks, was used to perform the process described in the title.  
　The NEAT library in Python was used for implementation.  
　The development work was also done during the time allowed for research and development at the Oly Research Institute, where I work.  
- [mountain climbing](http://qiita.com/ryo_grid/items/336e4208c76d110fdf6e)
- [Code](https://github.com/ryogrid/DQN_AI_gym)

#### [Simulation of an inverted pendulum and biped robot using deep reinforcement learning (DQN) in Open AI Gym](http://qiita.com/ryo_grid/items/94f3a95d1e8d2ccddd6a) 2017
　I used Open AI Gym, an AI simulation platform in Python, to simulate DQN learning.  
　The development work was also done during the time allowed for research and development at the Oly Institute, where I work.  
- [code](https://github.com/ryogrid/DQN_AI_gym)

#### [Othello-like AI with Deep Reinforcement Learning (DQN)](http://qiita.com/ryo_grid/items/72e1b64050650be3504b#reference-79c62cdb05727b0220d2) 2016
　Realized in Python using the deep learning framework Chainer. It learns and operates without any knowledge (heuristics) about Othello. It can also play against humans. I initially implemented the deep learning part with Chainer, but I rewrote it with TensorFlow and tried to speed up the learning process on a GPU instance (g2.xlarge) of AWS EC2. The acceleration seemed to be several to ten times faster.  
　The development work was also done during the time allowed for research and development at the Oly Research Institute, where I work.  
- [Code](https://github.com/ryogrid/RL_reversi)

#### [Game Server for Poker Using WebSockets (Python)](http://qiita.com/ryo_grid/items/d472bcd078ec9acc20cc) 2016
　I developed a poker (Texas Hold'em) game server in Python that can be played in a browser using WebSockets. The design of the server, in which operations are command-based and dealing is done by a human operator, made it possible to implement the server with a very small amount of code. Users can also chat with each other when playing.  
- [Code](https://github.com/ryogrid/chat-holdem)
  
#### [Arduino lamp to represent price changes in exchange](http://qiita.com/ryo_grid/items/062eabe34924822a9588) 2016
　Developed a lamp using Arduino to represent changes in currency exchange, using OANDA's REST API to get exchange rate information in real time and turn on the lamp every second.  
- [code](https://github.com/ryogrid/Arduino_learning/tree/master/usdjpy_lamp)
- [video of it in action](https://www.youtube.com/watch?v=LRH5X6kaR2E)

#### [Face Deviation Scouter](http://d.hatena.ne.jp/kanbayashi/20150917/p1) 2015-present
　I devised a method for determining a person's facial deviation based on similarity to the average face of a celebrity, and wrote an article about how to use Microsoft's Twisornot service. The same method was also made into a smartphone application (Android) and released on 11/16/2015, and as of 8/11/2016, 9 months later, it has been downloaded more than 22,000 times. The above article was picked up by Gigazine and other online media. An iOS version of the app was also developed, but it did not pass the review process and was not released because the concept of rating people was not approved.  
- [Code(Android)](https://github.com/ryogrid/GanmenScouter_android)
- [Code(iOS)](https://github.com/ryogrid/GanmenScouter)

#### [Cachibo](https://play.google.com/store/apps/details?id=com.dcatch) 2015
　An Android application that uses two smartphones to play virtual catch using the smartphone's accelerometer. Developed as a proof of concept for physical computing. An iOS version of the app was also developed, but it could not be released due to the App Store's policy of not allowing apps that may damage devices.   
- [Code(Android)](https://github.com/ryogrid/CatchBo_android)
- [Code(iOS)](https://github.com/ryogrid/CatchBo_ios)

#### [Challenge to KDDCUP2015](https://www.facebook.com/shen.l.liang/posts/10204117354401022) 2015
　I used neural networks (hierarchical perceptron, tried Deep Learning, RNN, etc.) and xgboost (logistic regression with gradient boosting) to predict user abandonment of web services. The final result ranked 225th with AUC 0.877 (821 total participants).  
- [code (python, ruby, lua)](https://github.com/ryogrid/kddcup2015)



#### [Community extraction and visualization on the subject of Twiter social graph](http://ryogrid.net/wiki/doku.php?id=projects:twitter%E3%82%BD%E3%83%BC%E3%82%B7%E3%83%A3%E3%83%AB%E3%82%B0%E3%83%A9%E3%83%95%E3%81%8B%E3%82%89%E3%81%AE%E3%82%B3%E3%83%9F%E3%83%A5%E3%83%8B%E3%83%86%E3%82%A3%E6%8A%%E6%87%BABD%E5%87%BA) 2010
　I performed data mining on the 280 million-edge Twitter social graph to extract communities and visualize them. Since the amount of preprocessing required for data mining was enormous, we implemented distributed processing using Amazon Elastic Map Reduce to improve efficiency.  
    
#### [P2P Nico-douga Cache Sharing Proxy](http://d.hatena.ne.jp/kanbayashi/20071229/p1) 2007
　An attempt to build a peer to peer (P2P) network to mutually cache Nico Nico Douga video data and contribute to server load reduction. An experimental prototype was implemented by adding a cache sharing function using P2PSocket to NicoCache_nl.  
    
#### [Svengali](http://d.hatena.ne.jp/kanbayashi/20100613/p1) 2010
　Distributed machine operation library for the cloud era (for Ruby language). Processes that were previously described in shell scripts can be described more concisely and flexibly.  
  
#### [TOFU-G (Tsukuba Open Framework for Using Grid technology)](http://sourceforge.jp/projects/tofu/) 2004
　A Java framework that enables easy operation of volunteer computing projects.  
    
#### [Collat'z anti exapmle@home project](https://web.archive.org/web/20060831193703/http://www2.117.ne.jp/~mat/dcomp/complete.htm#collanti) 2003
　A volunteer computing project to search for precedents for Collat'z arithmetic using Mersenne primes as candidates. I managed the project and wrote all the server and client programs myself. The computational part was developed in C and the rest in Visual Basic.  
    
#### [Hirameitter](http://ryogrid.net/idea/top) 2007
　A web service that takes the form of a Twitter bot and uses Twitter's reply function to collect and distribute ideas.  
    
#### [Kikker](http://www.slideshare.net/rawwell/sbm-presentation) 2006
　A user-personalized news site. A Web service that performs data mining (searching for similar documents using cosine similarity) and suggests Web pages tailored to the user. It has a learning function and optimizes the suggested Web pages based on the information on the Web pages that users have viewed via Kikker's page.  
  
#### [Hateboo Osekkai](http://www.slideshare.net/rawwell/sbm-presentation) 2006
　User personalized news site. A web service that performs data mining (collaborative filtering) to suggest web pages tailored to the user.  
    
#### [Hatena Bookmarking People](http://www.slideshare.net/rawwell/sbm-presentation) 2006
　A Web service that visualizes Hatena Bookmark favorite relationships in the form of a social graph.  
    
#### [Kookle](http://www.slideshare.net/rawwell/sbm-presentation) 2006
　A web directory service automatically generated from tag information of bookmarked pages collected from Hatena Bookmarks, an attempt to build something similar to Yahoo's web directory in a folksonomy-like way.  
    
#### [YougakuTube](http://www.outdex.net/diary/archives/2006/12/yougakutubeyoutube.shtml) 2006
　A web service that aggregates and presents music videos of Billboard ranked songs from Youtube (Western music version of CDTube).  
    
#### [What's up tter](http://d.hatena.ne.jp/kanbayashi/20070422/p1) 2007
　A web service that, given a Twitter user ID, extracts verbs and nouns contained in statements and visualizes what actions the user has taken in the past. 
- [Introduction site](http://twitternavi.net/2007/05/tter.html)
    
#### [Mohikan Chat](http://d.hatena.ne.jp/kanbayashi/20070303/p1) 2007
　Web-based real-time chat service for discussion and exchange of opinions about Web pages, allowing users to create chat rooms for each Web page. Developed based on KOCHA, an open source chat software.  
    
#### [Fault VM](http://www.ipsj.or.jp/award/9faeag0000004emc-att/3P_1.pdf) 2007
　A Virtual Machine that can simulate hardware failures. A type of software called a fault injector. A prototype was developed to evaluate software fault tolerance. The prototype was developed based on Xen.  
    
#### [SW-Agent](http://scholar.google.co.jp/scholar?cluster=6632496016795193268&hl=ja&as_sdt=0,5&as_vis=1) 2008-2010
　Developed the basic software to realize Sensing Web, a concept that aims to create a web environment using open sensor data. The user can remotely place a program for data processing in the vicinity of the sensor (privacy information is removed in the vicinity of the sensor and transferred to the user). ptrace-based system call emulation is used to realize a sandbox configuration and virtual devices.  

#### [D-Cloud](http://ryogrid.net/~ryo/dist/kanbayashi_master_thesis.pdf) 2009
　A large-scale test farm, D-Cloud, was developed; D-Cloud is based on Eucalyptus, an open source cloud building software. Users can test large-scale distributed systems without being bothered by their complexity, thanks to the automation of test environment construction and verification tasks and large-scale computing resources provided by D-Cloud. D-Cloud accelerates the testing process in software development. To support system construction and test execution in software testing of distributed systems, D-Cloud provides a means to define and execute tests intuitively and flexibly by using a description format that combines XML description and the Ruby language, which allows flexible description of behavior (= automatic test environment construction tool in a cloud environment, test scenario execution tool in a distributed environment). test scenario execution tools in a distributed environment.  
    

--- 

[ryo.contact(at)gmail.com](mailto:ryo.contact(at)gmail.com) (please replace "(at)" with @).
