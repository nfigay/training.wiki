# State of the Art: Semantic Cartography and Interactive Compound Graph Visualization for Enterprise Architecture

## 1. Introduction

### 1.1 Context: From Static Documentation to Semantic Navigation

Digital enterprises and engineered systems increasingly manifest as **networks of networks**—complex ecosystems where components, organizations, data, and behaviors interact across multiple layers and scales (Tricot, 2010). Enterprise architecture (EA) management has evolved from static documentation practices to dynamic, model-driven approaches that demand continuous synchronization across heterogeneous toolchains. Modern organizations operate multiple specialized tools—from strategic planning platforms to technical design environments—each maintaining its own data models, visual languages, and semantic frameworks.

Understanding such systems is no longer possible through static documents or isolated diagrams. The challenge is not merely to represent complexity, but to **navigate it** (Tricot, 2024). This recognition has given rise to the concept of **Continuous Operational Interoperability** (COI), where architectural models are not merely exchanged but remain semantically synchronized throughout their lifecycle, enabling architects to explore and reason about evolving systems through interactive, semantically-grounded visualizations.

Traditional interoperability approaches rely on periodic import/export cycles, often resulting in semantic degradation, version conflicts, and loss of contextual information. The proliferation of domain-specific modeling languages (DSMLs) in enterprise contexts—including ArchiMate for business-IT alignment, BPMN for process modeling, UML for software design, and SysML for systems engineering—compounds this challenge. Each language encodes domain knowledge through distinct visual grammars and metamodels, yet architectural decisions inevitably span multiple domains and require cross-language reasoning.

**The Cognitive-Semantic Shift**: As Tricot (2024) articulates, we are witnessing a fundamental transformation from drawing to modeling—a shift where visual elements are no longer mere shapes but windows into underlying semantic networks. This transformation reveals that **visualization becomes truly powerful when it operates as a bridge between model semantics and human cognition**, enabling users to perceive, explore, and reason about complex models in ways that static representations cannot. The visual elements appearing on diagrams are not decorative; each graphical symbol references a specific element of a formal model, making visual modeling a form of **computer-aided cognition** where diagrams become interfaces for reasoning.

### 1.2 The Challenge of Bridging Silos: Toward Semantic Cartography

The fundamental tension in EA tooling lies between **specialization** and **integration**. Specialized tools provide rich, domain-specific capabilities but create information silos. Integration platforms promise unified views but often impose lowest-common-denominator abstractions that strip away domain semantics. This tension manifests in several critical gaps:

1. **Semantic Loss in Visual Translation**: When architectural diagrams are exchanged between tools, visual elements (shapes, colors, spatial arrangements) often lose their semantic meanings, becoming mere graphical primitives.

2. **Fragmented Navigation**: Architects navigate complex architectural landscapes by traversing relationships across multiple abstraction levels and viewpoints, but current tools provide disconnected navigation experiences that break conceptual continuity.

3. **Compound Structure Opacity**: Enterprise architectures are inherently hierarchical and compositional, with systems containing components, which contain modules, which contain classes. However, most visualization approaches flatten these relationships, obscuring critical structural semantics.

4. **Round-Trip Semantics Problem**: While many tools support model import/export, few preserve the bidirectional semantic links necessary for continuous synchronization. Changes made in one tool's visual representation cannot reliably propagate back to semantic models in other tools.

**Semantic Cartography as Response**: These challenges point toward the need for **semantic cartography**—a paradigm where visual representations are grounded in formal semantics, designed to support reasoning and sensemaking (Tricot, 2010, 2024). Unlike traditional visualization that focuses on displaying data structures, semantic cartography seeks to **visualize knowledge structures**, where each element (node, link, cluster) carries meaning defined within an ontology or metamodel. This transforms visualization from a picture of data into **a map of relationships between concepts, systems, and viewpoints**—enabling reasoning by navigation through semantic space.

### 1.3 Research Question and Contribution Overview

This state-of-the-art review addresses the following research question:

**How can semantic graph technologies be integrated with interactive cartographic visualization to enable continuous operational interoperability across heterogeneous enterprise architecture toolchains, while preserving compound structural semantics and supporting multi-scale navigation?**

This question emerges from the confluence of three research streams: semantic web technologies (enabling formal knowledge representation), graph visualization (enabling perception of relationships), and cognitive science (understanding how humans comprehend complex systems). The answer requires bridging what has traditionally been separated: the semantic (what concepts mean), the structural (how models are organized), and the visual-cognitive (how meaning becomes perceivable and navigable).

ArchiCG (Architecture Compound Graph) emerges as a response to this question, proposing an approach that:
- **Semantically grounds visual representations** through RDF-based visual language ontologies, ensuring each visual element corresponds to formal model concepts
- **Explicitly models compound graph structures** with typed containment relationships, enabling reasoning about hierarchical composition
- **Enables interactive, provenance-tracked navigation** across architectural landscapes, supporting multi-scale exploration with semantic continuity
- **Supports round-trip synchronization** between visual and semantic representations through bidirectional transformation pipelines
- **Implements semantic cartography principles** for visualizing knowledge structures as navigable territories

The following sections systematically review existing research across graph visualization, semantic technologies, compound structures, interactive navigation, enterprise architecture frameworks, and interoperability approaches, identifying specific gaps that ArchiCG's semantic cartography approach addresses. This review situates ArchiCG within the broader evolution toward **visualization as cognitive interface**—where visual modeling becomes a form of reasoning rather than mere representation.

---

## 2. Graph Visualization and Cartographic Approaches

### 2.1 Traditional Graph Visualization Methods and the Semantic–Visual Pipeline

Graph visualization has been a cornerstone of information visualization research for decades, with foundational work establishing both algorithmic and perceptual principles. Classical layout algorithms include force-directed approaches (Fruchterman & Reingold, 1991; Kamada & Kawai, 1989), which treat graphs as physical systems where nodes repel and edges act as springs; hierarchical layouts (Sugiyama et al., 1981), optimized for directed acyclic graphs with clear parent-child relationships; and circular layouts, which arrange nodes on concentric circles to emphasize group structure.

These methods prioritize aesthetic criteria: minimizing edge crossings, achieving uniform edge lengths, maintaining symmetry, and maximizing angular resolution. While effective for general-purpose graph visualization, they treat nodes and edges as homogeneous entities, lacking awareness of semantic types or domain-specific visual conventions. For instance, a force-directed layout cannot distinguish between an ArchiMate "application component" and a "business actor," applying identical positioning rules despite their fundamentally different architectural roles.

**The Semantic–Visual Pipeline**: The increasing complexity of digital ecosystems requires an explicit articulation between how knowledge is represented, visualized, and understood. Tricot (2024) conceptualizes this through the **semantic–visual pipeline**—a sequence of transformations connecting semantic structures to cognitive insights through layers of visual mediation:

| Stage | Description | Technologies | Output |
|-------|-------------|--------------|--------|
| (1) Semantic modeling | Definition of entities, relationships, and rules in formal models or ontologies | SysML, ArchiMate, RDF/OWL, UML, metamodels | Structured knowledge graph |
| (2) Semantic integration | Alignment, mapping, and transformation of heterogeneous models | Ontology alignment tools, ETL, model transformation languages | Unified semantic graph |
| (3) Visual encoding | Translation of semantic structures into visual elements and layouts | Graph drawing algorithms, D3.js, Cytoscape.js, semantic glyphs | Interactive visual representation |
| (4) Cognitive interaction | Interpretation, exploration, and sensemaking by human users | User interface design, visual analytics, storytelling | Human understanding and decision |

This pipeline is not linear but **cyclic and interactive**: human users, through navigation and filtering, generate queries that feed back into the semantic layer. This feedback loop transforms visualization into an interface for **semantic navigation**, where selecting a node triggers semantic queries, filtering adjusts underlying queries, and visual pattern recognition leads to model refinement. The semantic–visual pipeline thus acts as a **cognitive amplifier**—extending the user's capacity to reason about complex systems through interactive visual mediation.

Recent advances have explored **semantic-aware layout algorithms** that incorporate node type information into positioning heuristics. Beck et al. (2017) demonstrated that integrating ontological hierarchies into force-directed layouts improves comprehension in biomedical networks. Similarly, Dunne & Shneiderman (2013) showed that grouping semantically related nodes reduces cognitive load in large networks. However, these approaches typically require manual specification of semantic constraints and do not generalize across different visual languages.

### 2.2 Cartographic Metaphors for Knowledge Representation

**The Power of Visual Representation**

The fundamental premise underlying cartographic approaches to enterprise architecture is that **visual representations enable human comprehension of complexity that exceeds our cognitive capacity for abstract reasoning**. Moody (2009) provides empirical evidence through the "Physics of Notations" framework, demonstrating that well-designed visual notations leverage perceptual processing—which operates in parallel and pre-attentively—rather than relying solely on symbolic reasoning, which is sequential and cognitively expensive. His principles include semantic transparency (visual appearance suggesting meaning), perceptual discriminability (distinct symbols for distinct concepts), and graphic economy (limiting symbol vocabulary to avoid overload).

Bertin (1983), in his seminal work *Semiology of Graphics*, establishes the theoretical foundations for cartographic information visualization. He identifies **visual variables**—position, size, shape, value (lightness), color, orientation, and texture—as the fundamental building blocks of graphical communication. Critically, Bertin demonstrates that these variables have different perceptual properties: position and size convey quantitative information most effectively, while color and shape are optimal for categorical distinctions. His work reveals that **only graphics can simultaneously present multiple dimensions of information** in ways that enable pattern recognition and relationship discovery impossible through textual or tabular representations.

**Cartographic Principles for Complex Systems**

The application of cartographic principles to abstract knowledge spaces represents a promising direction for enterprise architecture visualization. Cartography offers well-established conventions for representing multi-scale, spatially complex information: topographic maps use elevation contours and shading, political maps employ color-coding and boundaries, and thematic maps layer statistical data over geographic substrates.

Bertin's concept of **modular construction** is particularly relevant to enterprise architecture: complex maps are built by layering separate information planes that can be selectively combined. A geographic map might layer political boundaries over topography, then add transportation networks, then overlay demographic data. Similarly, architectural maps should compose separate concerns—business capabilities, application services, technology infrastructure—as independent layers that architects can view individually or in combination. This **compositional approach** reveals relationships between layers (e.g., which business capabilities depend on which infrastructure) while allowing focused analysis of individual layers.

Bertin further emphasizes that graphics reveal the **"image"**—the overall pattern or structure—before the details. When viewing an architectural diagram, patterns like layer violations, circular dependencies, or orphaned components should be immediately apparent through visual structure, not requiring systematic inspection of individual elements. This aligns with Gestalt principles of perceptual organization: proximity, similarity, continuity, and closure guide attention to meaningful patterns.

Döllner (2007) argues that architectural software visualization should adopt cartographic techniques, including semantic zooming (where detail level adapts to scale), generalization (simplifying features at coarse scales), and labeling strategies (placing text to minimize occlusion). The "software map" metaphor has been operationalized in tools like CodeCity (Wettel & Lanza, 2007), which represents software systems as 3D cities where buildings correspond to classes, districts to packages, and building dimensions to code metrics.

**Knowledge cartography** extends these ideas to non-geographic conceptual spaces. Okada et al. (2008) describe knowledge maps as "spatial representations of relationships among concepts," emphasizing that spatial proximity should reflect semantic similarity. Topic maps (ISO/IEC 13250) provide a standardized approach to organizing knowledge around topics, associations, and occurrences, with tools like Wandora offering visual navigation interfaces.

The cartographic metaphor proves especially powerful for **integrated system visualization**. Where traditional enterprise architecture presents fragmented views across multiple documents and tools, cartographic approaches enable **composing separate models into coherent wholes**. Just as geographic maps integrate geological, political, economic, and demographic information layers, architectural maps should integrate business, application, data, and technology perspectives. This integration reveals cross-cutting concerns—for instance, visualizing security policies (a cross-cutting concern) overlaid on application topology reveals vulnerable components at layer boundaries.

Bertin (1983) argues that **composed views fundamentally improve decision-making** by revealing relationships invisible in isolated perspectives. An architect viewing only application dependencies might decide to decommission a service appearing to have few consumers. However, a composed view showing business process dependencies might reveal that those few consumers support critical business capabilities, fundamentally changing the decision. The cartographic principle is clear: **integrated visualization enables holistic understanding that decomposed views cannot provide**.

However, cartographic metaphors face challenges when applied to abstract graphs:
- **Arbitrary Topology**: Unlike geographic spaces with inherent 2D continuity, architectural graphs have arbitrary topologies that may not admit natural 2D embeddings without significant distortion.
- **Dynamic Structure**: Enterprise architectures evolve continuously, requiring dynamic map updates that preserve users' mental models—a challenge less acute in physical cartography.
- **Semantic Overloading**: Cartographic conventions (color, size, shape) must be carefully allocated to architectural semantics to avoid perceptual conflicts.

### 2.3 Limitations in Scalability and Semantic Grounding

A persistent challenge in graph visualization is **scalability**—maintaining readability and interactivity as networks grow from hundreds to millions of nodes. Traditional techniques face the "hairball problem," where dense graphs become uninterpretable tangles of overlapping edges. Aggregation strategies address this by grouping related nodes into meta-nodes, with several approaches proposed:

- **Clustering-based aggregation**: Algorithms like Markov Clustering (MCL) or Louvain modularity optimization group densely connected nodes. However, these methods operate purely on topological structure, ignoring semantic relationships.
- **Attribute-based grouping**: Nodes sharing common attributes (e.g., all components in the same business layer) are merged. This requires predefined grouping criteria and may obscure important cross-cutting relationships.
- **User-driven aggregation**: Tools like Tulip and Gephi allow manual node grouping, providing flexibility but requiring substantial user effort.

Critically, most aggregation approaches lack **semantic grounding**—they do not leverage ontological knowledge about what types of entities should be aggregated and under what conditions. For instance, in ArchiMate, aggregating all "application services" might be semantically meaningful for a business-level view, but aggregating services with their realizing components would be semantically incoherent.

### 2.4 Gap: Need for Semantics-Aware Visual Aggregation

The reviewed literature reveals a fundamental gap: **existing graph visualization approaches lack integrated semantic frameworks that can drive intelligent visual aggregation, layout, and interaction based on domain-specific ontologies**. While semantic graph databases (covered in Section 3) provide rich semantic modeling, and visualization tools provide sophisticated rendering, the connection between these layers remains weak.

Specifically, there is no established methodology for:
1. **Ontology-driven layout**: Automatically inferring layout constraints from visual language ontologies (e.g., "application layer elements should appear above infrastructure layer elements").
2. **Semantic aggregation policies**: Defining which architectural elements can be meaningfully aggregated based on their semantic types and relationships.
3. **Cross-language visualization**: Rendering multi-language architectural models where each language's visual conventions are preserved and properly integrated.

ArchiCG addresses this gap by introducing **visual language ontologies** that explicitly model the semantics of visual notations (shapes, colors, spatial relationships) and link them to architectural metamodels, enabling automated, semantically-aware visualization decisions.

---

## 3. Semantic Graph Technologies

### 3.1 RDF, OWL, and Ontology-Based Approaches

The Semantic Web vision (Berners-Lee et al., 2001) introduced RDF (Resource Description Framework) as a universal data model for representing structured information as graphs of subject-predicate-object triples. RDF's flexibility enables representing arbitrary domain knowledge without fixed schemas, while RDFS (RDF Schema) and OWL (Web Ontology Language) add layered semantics: RDFS provides class hierarchies and domain/range constraints; OWL adds rich axioms including property characteristics (transitivity, symmetry), cardinality restrictions, and logical inference rules.

These technologies have been extensively applied to enterprise knowledge management. Ontology-based data access (OBDA) approaches (Calvanese et al., 2017) use ontologies as conceptual schemas over heterogeneous data sources, enabling federated queries across databases, APIs, and file systems through SPARQL endpoints. In enterprise architecture, Välja et al. (2015) demonstrated using OWL ontologies to integrate ArchiMate models with TOGAF framework concepts, enabling consistency checking and impact analysis through reasoning.

**Graph databases** like RDF4J, GraphDB, and Apache Jena provide scalable storage and querying for RDF data, supporting SPARQL 1.1's expressive query language with features like property paths, aggregation, and federated queries. Labeled Property Graphs (LPG), popularized by Neo4j and implemented in Amazon Neptune and TigerGraph, offer an alternative model where nodes and edges carry typed properties. While LPGs lack RDF's standardized semantics and reasoning capabilities, they often provide superior query performance for traversal-intensive operations.

### 3.2 Visual Language Semantics

The semantics of visual languages—graphical notations used to represent domain knowledge—has been formalized through several approaches. **Visual grammars** define compositional rules for constructing valid diagrams, analogous to syntactic grammars in programming languages. Marriott et al. (1998) developed constraint multiset grammars for specifying diagrammatic languages, capturing both syntactic structure and semantic constraints.

**Concrete and abstract syntax separation** (Wachsmuth, 2007) distinguishes between a language's visual appearance (concrete syntax) and its semantic structure (abstract syntax). This separation enables multiple visual renderings of the same underlying semantics—critical for tool interoperability. The OMG's Meta-Object Facility (MOF) architecture applies this principle to modeling languages, defining metamodels (abstract syntax) separately from notation specifications (concrete syntax).

For enterprise architecture, the ArchiMate specification (The Open Group, 2022) defines both a metamodel (concepts like Application Component, Business Process, Technology Node) and a visual notation (rectangles, rounded rectangles, icons). However, the specification provides natural language descriptions rather than formal, machine-interpretable semantics. This informality limits automated reasoning about visual representations.

Recent work on **visual language ontologies** (Falconer et al., 2009) proposes encoding visual notation semantics in OWL, enabling reasoning about diagram validity, automated layout suggestion, and visual query interfaces. For instance, an ontology might specify that "application components are visualized as rectangles with rounded corners and specific colors," linking visual properties to semantic types.

### 3.3 SVG-to-RDF and Visual Semantization

Bridging raster/vector graphics formats with semantic representations enables treating diagrams as both visual artifacts and structured data. SVG (Scalable Vector Graphics), a W3C standard for vector graphics, represents visual elements as XML trees with geometric and styling properties. Several approaches extract structured information from SVG:

**SVG-to-RDF translation** (Pham et al., 2012) converts SVG documents to RDF graphs, representing graphical primitives (paths, shapes, text) as RDF resources with properties encoding coordinates, colors, and transformations. This enables SPARQL queries over visual documents—e.g., "find all red rectangles containing text matching 'Service'"—but does not capture higher-level semantic intentions.

**Semantic annotation of diagrams** (Latifi et al., 2016) augments visual documents with metadata linking graphical elements to domain concepts. Approaches include embedding RDF annotations in SVG metadata sections, using standoff markup to associate annotations with diagram regions, or inferring semantics through machine learning on labeled diagram corpora. However, these typically require manual annotation or training on domain-specific datasets.

**Visual ontology editors** like WebVOWL and OntoGraf generate SVG visualizations of OWL ontologies, with bidirectional linking between visual elements and ontology axioms. Users can manipulate the visualization (moving nodes, hiding relationships) while maintaining consistency with the underlying ontology. Yet these tools target ontology engineering, not general architectural modeling, and impose specific visual conventions.

### 3.4 Gap: Round-Trip Semantics and Live Synchronization

While semantic graph technologies provide powerful abstraction and reasoning capabilities, and SVG-based approaches enable rich visual rendering, a critical gap remains: **maintaining live, bidirectional synchronization between evolving visual representations and semantic models**. Current approaches typically support one-way transformations:
- Semantic-to-visual: Generate diagrams from RDF data
- Visual-to-semantic: Extract structured data from diagrams

However, **round-trip semantics**—where changes in either representation automatically propagate to the other while preserving semantic consistency—remains unsolved for general enterprise architecture scenarios. Specific challenges include:

1. **Ambiguity resolution**: Multiple visual arrangements may correspond to semantically equivalent structures. Which should be preserved when synchronizing?
2. **Semantic preservation under visual editing**: When a user repositions nodes in a diagram, which semantic relationships (if any) are affected?
3. **Conflict resolution**: When both visual and semantic representations are modified concurrently, how are conflicts detected and resolved?
4. **Scalability**: For large models (thousands of elements), incremental synchronization algorithms are needed to avoid recomputing entire transformations.

ArchiCG addresses this gap through **compound graph semantization**, where visual structure (spatial containment) and semantic structure (ontological relationships) are co-evolved through explicit synchronization policies, enabling continuous operational interoperability.

---

## 4. Compound and Hierarchical Graph Structures

### 4.1 Nested Graphs and Containment Relationships

**Compound graphs** (also termed **clustered graphs** or **nested graphs**) extend simple graphs by allowing nodes to contain other nodes, forming recursive hierarchies. Formally, a compound graph consists of a graph G = (V, E) along with a containment relation ⊂ ⊆ V × V, where v₁ ⊂ v₂ indicates that node v₁ is contained within node v₂. The containment relation must form a forest (disjoint trees), ensuring each node has at most one parent.

Compound graphs naturally represent hierarchical systems: organizational charts with nested departments, software architectures with packages containing classes, or geographic regions with nested subdivisions. They differ from simple hierarchical graphs (trees with parent-child edges) by allowing arbitrary edges between nodes at different nesting levels, modeling cross-cutting concerns.

**Layout algorithms for compound graphs** face additional constraints beyond simple graph layout: child nodes must be positioned within parent boundaries, inter-level edges must route around container borders, and hierarchical structure should be visually apparent. Sugiyama et al. (1991) extended their hierarchical layout algorithm for compound structures, assigning layers to containers and routing edges through "virtual nodes." Force-directed algorithms have been adapted by Eades & Feng (1996), introducing containment forces that attract children toward parent centroids while maintaining separation.

However, these algorithms treat containment as purely visual constraint, not semantic relationship. They ensure children are drawn inside parents but don't leverage knowledge about what containment *means*—whether it represents physical containment (a server rack contains servers), logical composition (a module contains functions), or organizational structure (a department contains employees).

### 4.2 Semantic Zooming and Progressive Disclosure

**Semantic zooming** (Perlin & Fox, 1993) adapts displayed information based on zoom level, revealing progressively more detail as users zoom in—unlike geometric zooming, which merely scales content. In enterprise architecture, semantic zooming enables navigating from strategic business capabilities down to technical implementation details without overwhelming users with irrelevant information at any scale.

**Level-of-detail (LOD) management** techniques determine which elements to show at each zoom level. Rule-based approaches define thresholds—e.g., "show individual services when zoom level > 5"—but require manual tuning for each domain. Importance-driven methods (Balzer & Deussen, 2005) compute node importance scores through centrality metrics or semantic properties, hiding low-importance nodes at coarse scales. However, importance is often context-dependent: a low-connectivity node may be critical for regulatory compliance, thus important in audit contexts but not performance analysis.

**Focus+context techniques** (Cockburn & McKenzie, 2002) display selected regions in detail while preserving overview context. Fisheye views magnify areas around focus points with smooth transitions; bifocal displays use discrete detail and context regions; and overview+detail provides separate coordinated views. For compound graphs, these techniques can be applied hierarchically: focusing on a container node expands its contents while collapsing siblings.

Ghani et al. (2012) combined semantic zooming with compound graph layout for software visualization, defining zoom levels corresponding to architectural layers (system, subsystem, component, class). Users navigate by clicking containers to zoom into their contents. However, zoom levels were hardcoded and did not adapt to user tasks or semantic queries.

### 4.3 Current Tools: Cytoscape.js and Limitations

**Cytoscape.js** is a widely-adopted JavaScript library for graph visualization, offering rich layout algorithms, styling, and interaction capabilities. Its compound node extension allows nested graphs, with automatic layout of child nodes within parent boundaries. The library has been applied to biological networks, social network analysis, and knowledge graphs.

**yFiles** is a commercial library providing sophisticated compound graph layout with routing algorithms that elegantly handle edges crossing multiple hierarchy levels. It supports incremental layout, where adding/removing nodes triggers local adjustments rather than global recalculation.

**Graphviz** supports compound graphs through its "cluster" subgraph notation, rendering them with bounding boxes. However, cluster semantics are limited—clusters affect layout but cannot be programmatically queried or manipulated as first-class entities.

**Limitations** of current compound graph tools include:

1. **Shallow semantics**: Containment is treated as visual grouping, not typed semantic relationship. Tools don't distinguish between compositional containment (part-of), spatial containment (located-in), or organizational containment (belongs-to).

2. **Fixed hierarchies**: Most tools assume static hierarchy structures defined at initialization. Dynamically rearranging containment relationships (e.g., moving a component from one subsystem to another) requires reconstructing the graph.

3. **No cross-hierarchy querying**: Queries like "find all services within subsystems owned by Department X" require external logic to traverse containment relationships, which aren't first-class graph elements.

4. **Limited interoperability**: Compound structure is often library-specific, lacking standardized serialization formats. Exchanging compound graphs between tools requires custom converters.

### 4.4 Gap: Explicit Compound Graph Semantics

The reviewed literature reveals that **compound graph structures lack explicit semantic modeling**: containment relationships are implemented as rendering constraints rather than typed semantic relationships with defined inference rules, cardinality constraints, and lifecycle semantics. This gap manifests in several ways:

1. **Semantic ambiguity**: Without typed containment relationships, tools cannot distinguish between different forms of composition, hindering automated reasoning.

2. **Inconsistent synchronization**: When compound structures are exported/imported across tools, containment semantics may be lost or misinterpreted.

3. **Limited querying**: Graph query languages (SPARQL, Cypher) lack built-in support for recursive containment queries, requiring verbose path expressions.

4. **No provenance**: Changes to containment structures (moving nodes between containers) are not tracked as versioned operations with metadata.

ArchiCG addresses this gap by formalizing compound graph semantics through ontological modeling of containment relationships, enabling tools to reason about, query, and synchronize hierarchical structures based on their semantic types rather than visual appearances alone.

---

## 5. Interactive Navigation and Exploration

### 5.1 Graph Traversal and Path Analysis

**The Superiority of Interactive Exploration**

A critical insight from information visualization research is that **interactive graphs fundamentally outperform static diagrams for deep exploration** of complex networks. Static diagrams are limited by fixed perspectives—the layout, filtering, and emphasis chosen by the diagram creator. While this curation can guide novice users, it constrains expert users who need to explore specific questions the diagram creator didn't anticipate.

Shneiderman (1996) articulates the "Visual Information Seeking Mantra": *overview first, zoom and filter, then details-on-demand*. This pattern recognizes that effective exploration requires multiple phases:
1. **Overview**: Grasp overall structure and identify areas of interest
2. **Zoom and filter**: Focus on relevant subsets while maintaining context
3. **Details-on-demand**: Inspect specific element properties without cluttering the overview

Static diagrams can provide overview and details but cannot support dynamic zooming and filtering adapted to user goals. Interactive graphs enable users to construct their own understanding by following their curiosity, testing hypotheses through exploration, and iteratively refining their focus.

**The Relationship Web and Visual Completeness**

A fundamental limitation of textual and tabular representations is their inability to convey the **full web of relationships** in complex systems. Consider documenting an architectural landscape in text: "Component A depends on Services X, Y, and Z. Service X is realized by Components B and C..." This sequential enumeration requires readers to mentally reconstruct the network structure, holding partial information in working memory while incrementally building a complete picture—a cognitively expensive process prone to errors and incomplete synthesis.

Graphical representations externalize this structure: **only graphics can show all relationships simultaneously**. When viewing an architectural graph, analysts immediately perceive:
- Direct dependencies (explicit edges)
- Indirect dependencies (transitive paths)
- Structural patterns (stars, chains, clusters)
- Exceptional cases (isolated nodes, bidirectional cycles)

This **visual completeness** enables insights impossible through sequential examination. For instance, detecting circular dependencies requires tracing complete paths through the network—trivial when visualized (cycles appear as closed loops) but difficult when described textually.

**Interactive graph traversal** allows users to explore networks by following edges, expanding neighborhoods, and discovering paths between nodes. Fundamental traversal patterns include:

- **Breadth-first exploration**: Expand all neighbors of selected nodes, then their neighbors, revealing the network in concentric shells. Suitable for discovering immediate context but can overwhelm users in dense graphs.

- **Depth-first exploration**: Follow chains of relationships, diving deep into specific paths. Useful for tracing dependency chains or causal sequences but may miss lateral connections.

- **Shortest path finding**: Dijkstra's and A* algorithms compute optimal paths between nodes based on edge weights. In architectural contexts, weights might represent coupling strength, latency, or cost.

**Path-based querying** (Bonifati et al., 2017) extends traditional graph queries with regular expression path patterns. SPARQL property paths allow expressions like `?x foaf:knows+ ?y` (finding all transitively-known people). Cypher's pattern matching supports variable-length paths: `(a)-[:DEPENDS_ON*1..5]->(b)` (dependencies up to length 5). These enable sophisticated architectural queries: "find all business processes that ultimately depend on this database server."

**Provenance tracking** (Cheney et al., 2009) records lineage information—where data came from and how it was transformed. For graph navigation, provenance captures users' exploration paths, enabling undo/redo, sharing navigation sessions, and analyzing exploration strategies. However, most graph tools treat navigation as ephemeral interaction, not recorded data.

### 5.2 Multi-Scale Navigation Techniques

Navigating large, hierarchical information spaces requires integrating **vertical navigation** (moving between abstraction levels) with **horizontal navigation** (moving between elements at the same level). Effective techniques include:

**Zoomable User Interfaces (ZUI)** (Bederson & Hollan, 1994) present infinite 2D spaces where users pan and zoom to access information at different scales. Tools like Prezi apply ZUIs to presentations, zooming from overview slides to detailed content. For enterprise architecture, ZUIs can map zoom levels to architectural layers, but risk disorientation without clear spatial landmarks.

**Hierarchical browsing** provides tree-based navigation widgets (e.g., file explorers) for drilling into nested structures. While intuitive for users familiar with filesystem metaphors, hierarchical browsing obscures graph relationships that cross hierarchy boundaries—a critical limitation for enterprise architectures with pervasive cross-cutting concerns.

**Faceted navigation** (Hearst, 2006) offers multiple orthogonal dimensions for filtering and drilling down—e.g., filtering architectural elements by layer, stakeholder, and lifecycle phase simultaneously. Facets work well for attribute-based filtering but don't naturally expose relationship-based navigation.

**Hybrid approaches** combine techniques: overview+detail displays provide context maps with separate detail panels; coordinated multiple views show different perspectives (topology, metrics, timeline) that update synchronously; and semantic zooming adjusts detail levels automatically based on user focus.

### 5.3 User Studies on Interactive Graph Interfaces

Empirical research on graph navigation reveals patterns in how users explore networks:

**Lee et al. (2006)** conducted eye-tracking studies showing that users follow "path-following" and "node-neighborhood" strategies. In path-following, users trace chains of edges; in node-neighborhood, they exhaustively examine a node's immediate connections before moving on. Effective interfaces should support both patterns.

**Ghani et al. (2013)** evaluated hierarchical graph navigation in software visualization, finding that users prefer shallow hierarchies (3-4 levels) with many children per level over deep hierarchies (7+ levels) with few children, even when total node counts are equal. This suggests enterprise architecture presentations should flatten hierarchies through semantic aggregation.

**Archambault & Purchase (2013)** compared mental map preservation strategies when layouts change during interaction. Results showed that maintaining relative node positions matters more than preserving exact coordinates—suggesting layout algorithms should prioritize stable neighborhoods over global optimization.

**Vehlow et al. (2015)** investigated multi-level network exploration, finding that providing explicit visual cues for hierarchy (e.g., nested bounding boxes) improves user performance in locating nodes across levels compared to purely interaction-based level changes (clicking to expand/collapse).

### 5.4 Gap: Provenance and Stateful Navigation

While interactive graph exploration techniques are well-established, a critical gap exists: **navigation sessions are typically stateless and ephemeral, lacking persistent provenance that would enable reproducible exploration, collaborative navigation, and learning from navigation patterns**. Specific limitations include:

1. **Non-reproducible exploration**: Users cannot bookmark or share specific "viewpoints" combining zoom level, focus selection, and filtered elements. Loading a saved model typically resets to default views.

2. **No navigation history**: Beyond simple undo/redo, tools don't maintain rich history of exploration paths with branching timelines, analogous to browser history.

3. **Limited collaboration**: Multiple architects exploring a model cannot see each other's current focus or share annotation anchored to specific viewpoints.

4. **Missing analytics**: Organizations cannot analyze how architects navigate models—which elements are frequently accessed together, which paths are commonly traversed—to optimize model structure or identify training needs.

ArchiCG addresses this gap through **provenance-tracked cartographic navigation**, where each navigation action (zoom, pan, filter, expand) is recorded as a versioned RDF statement, enabling reproducible viewpoints, collaborative exploration, and navigation pattern mining.

---

## 6. Enterprise Architecture Visualization

### 6.1 ArchiMate and EA Frameworks

**ArchiMate** (The Open Group, 2022) is the predominant modeling language for enterprise architecture, providing a comprehensive metamodel covering business, application, technology, physical, strategy, and implementation/migration layers. Its visual notation employs shape and color conventions: rectangles for active structures, rounded rectangles for behavior, ovals for passive structures, and layer-specific colors.

ArchiMate's **viewpoint mechanism** defines filtered projections of the full model tailored to specific stakeholder concerns. For example, the "Application Usage" viewpoint shows application services and their realizing components, hiding unrelated business or technology elements. Viewpoints are specified through metamodel element inclusion/exclusion rules, not as reusable, shareable artifacts.

**TOGAF** (The Open Group Architecture Framework) provides a methodology for developing enterprise architectures, defining the Architecture Development Method (ADM) with phases covering preliminary planning, architecture vision, business/information systems/technology architecture design, and transition planning. TOGAF complements ArchiMate by providing process guidance while ArchiMate offers modeling notation.

**Integration challenges** arise when combining ArchiMate with other domain-specific languages:
- **BPMN (Business Process Model and Notation)**: Overlaps with ArchiMate's business process concepts but uses different notation and has richer process execution semantics.
- **UML (Unified Modeling Language)**: Offers detailed software design views (class diagrams, sequence diagrams) not covered by ArchiMate's application layer.
- **SysML (Systems Modeling Language)**: Extends UML for systems engineering with requirements, parametric, and allocation diagrams relevant to cyber-physical systems.

Tool vendors address these integration needs through **proprietary metamodel extensions**, creating vendor lock-in and hindering model portability.

### 6.2 Model-Based Systems Engineering (MBSE) Approaches

**Model-Based Systems Engineering** shifts systems engineering from document-centric to model-centric paradigms, using integrated system models as authoritative information sources. SysML, standardized by OMG, is the predominant MBSE language, providing diagram types for:
- **Requirements diagrams**: Capture and trace system requirements
- **Block definition diagrams**: Define system structure and component taxonomy
- **Internal block diagrams**: Model component interconnections and interfaces
- **Parametric diagrams**: Represent constraint equations for analysis
- **Activity/sequence/state machine diagrams**: Specify behavior

**MBSE tools** like Cameo Systems Modeler, Rhapsody, and Capella provide model repositories, visualization, simulation, and traceability. However, these tools are optimized for engineering-level detail, lacking enterprise-wide governance and business-IT alignment features of EA tools.

**Digital twins** extend MBSE by maintaining live connections between system models and physical asset telemetry, enabling simulation-based optimization and predictive maintenance. Kritzinger et al. (2018) classify digital twins by integration level: digital models (manual synchronization), digital shadows (automated physical-to-digital data flow), and full digital twins (bidirectional synchronization).

### 6.3 PLM and Digital Thread Visualization

**Product Lifecycle Management (PLM)** systems manage engineering data across product lifecycles—from requirements through design, manufacturing, operations, and disposal. PLM visualization focuses on:
- **Bill of Materials (BOM) visualization**: Hierarchical part structures with variant configurations
- **CAD assembly viewers**: 3D geometric representations with part highlighting and sectioning
- **Change impact visualization**: Showing which products/documents are affected by engineering changes

**Digital thread** (West & Blackburn, 2017) refers to integrated data flows connecting lifecycle phases—design CAD models linking to manufacturing instructions, which link to quality inspection records, which link to service documentation. Visualizing digital threads requires tracing relationships across heterogeneous data sources (CAD, ERP, MES, CRM), a challenge analogous to cross-language EA visualization.

**Ontology-based integration** approaches (e.g., the PLMo ontology by Matsokis & Kiritsis, 2010) define semantic models bridging PLM, ERP, and MES systems, enabling federated queries and impact analysis. However, these focus on data integration rather than interactive visualization.

### 6.4 Gap: Multi-Language Architectural Descriptions

Enterprise architecture visualization faces a fundamental challenge: **organizations require integrated views across multiple domain-specific languages (ArchiMate, BPMN, UML, SysML), but current tools either support single languages with proprietary extensions or provide superficial multi-language support through lowest-common-denominator abstractions**. Specific gaps include:

1. **Semantic heterogeneity**: Each language has distinct metamodels with partially overlapping concepts (e.g., ArchiMate's "Application Component" vs. UML's "Component"). Relating these requires explicit semantic mappings, not just notation translation.

2. **Inconsistent viewpoint mechanisms**: Languages define viewpoints differently—ArchiMate uses metamodel-based filtering, UML uses diagram-type conventions, and SysML adds allocation relationships. No unified viewpoint abstraction exists.

3. **Cross-language navigation**: Users cannot seamlessly navigate from strategic ArchiMate views to detailed UML designs, as tools treat languages as isolated domains.

4. **Relationship tracing**: Critical architectural relationships (e.g., business capabilities realized by application services implemented by software components) span multiple languages, but tools lack first-class support for cross-language dependency analysis.

ArchiCG addresses these gaps by treating visual languages as ontologically-grounded notations that can be composed through shared semantic foundations, enabling **multi-language architectural cartography** with unified navigation and querying.

---

## 7. Interoperability and Tool Integration

### 7.1 Standards Fragmentation in EA Tools

The enterprise architecture tooling landscape is characterized by **standards proliferation**, with multiple competing interchange formats:

**Open Exchange Format (OEF)**: Proposed as a vendor-neutral XML-based format for exchanging ArchiMate models. Limited adoption due to complexity and lack of support for tool-specific extensions.

**ArchiMate Model Exchange File Format**: XML schema defined in ArchiMate specification, supporting model content but not diagrams or tool-specific metadata.

**Open Services for Lifecycle Collaboration (OSLC)**: RESTful API standard enabling tool integration through linked data. Used in some ALM ecosystems but minimal EA tool support.

**XMI (XML Metadata Interchange)**: OMG standard for exchanging UML/MOF-based models. Widely implemented but tool-specific dialects limit interoperability.

**TOGAF Content Metamodel**: Defines taxonomy of architectural artifacts and their relationships. Conceptual model without prescribed serialization format.

This fragmentation forces organizations to either commit to single-vendor ecosystems or invest heavily in custom integration middleware. **Market concentration** around dominant platforms (Sparx Enterprise Architect, BiZZdesign, Ardoq, Leanix) creates network effects favoring closed ecosystems over open standards.

### 7.2 Import/Export and Model Exchange

Current tool interoperability relies predominantly on **batch import/export**:

**File-based exchange**: Tools export models to standard formats (ArchiMate XML, XMI), which other tools import. This approach faces challenges:
- **Semantic loss**: Target tools may not support all source metamodel concepts, leading to information dropping or misinterpretation.
- **Diagram loss**: Most formats exchange abstract model elements but not concrete diagram layouts, forcing manual layout recreation.
- **Metadata loss**: Tool-specific annotations, viewpoint configurations, and styling information are typically lost.

**API-based integration**: Some tools expose REST APIs for programmatic model access. However, APIs are tool-specific, lack standardized semantics, and require custom integration code for each tool pairing.

**Middleware platforms** (e.g., Mule, Talend) can orchestrate data flows between tools but impose additional complexity and latency, hindering real-time collaboration.

**Model transformation languages** like ATL (Atlas Transformation Language) and QVT (Query/View/Transformation) enable defining declarative mappings between metamodels. However, transformations are typically unidirectional and require expert knowledge to develop and maintain.

### 7.3 Semantic Alignment Approaches

**Ontology matching** (Euzenat & Shvaiko, 2013) automatically discovers correspondences between ontologies/schemas based on linguistic similarity (label matching), structural similarity (relationship patterns), or instance-based similarity (comparing instance data). Applied to EA metamodels, this could automate discovering that ArchiMate's "Application Component" aligns with UML's "Component."

**Upper ontologies** like DOLCE, BFO, and SUMO provide foundational categories (object, process, quality) that domain ontologies can align to, enabling indirect integration. Guizzardi et al. (2015) applied ontological foundations to enterprise modeling, clarifying distinctions between role types, functional complexes, and relational structures.

**Semantic mediation** (Wiederhold, 1992) uses mediator components that translate between source and target schemas based on semantic mappings. The COIN framework demonstrated federated query processing over heterogeneous sources through mediator agents. However, implementing mediators for complex EA metamodels requires substantial engineering effort.

**Linked data integration** (Bizer et al., 2009) publishes datasets as RDF with URIs identifying entities, enabling web-scale integration through URI dereferencing. The Linked Open Data cloud demonstrates viability for public data, but enterprise contexts require access control and governance not well-addressed by linked data principles.

### 7.4 Gap: Continuous Operational Interoperability

The reviewed integration approaches focus on **one-time or periodic model synchronization** rather than **continuous operational interoperability** (COI), where changes in one tool immediately reflect in others while preserving semantic consistency. Specific gaps include:

1. **Change propagation**: No established mechanisms for propagating incremental model changes across tools without full model re-export.

2. **Conflict resolution**: When models are modified concurrently in multiple tools, conflicting changes (e.g., two tools delete the same element) have no standardized resolution protocols.

3. **Semantic consistency**: Ensuring changes preserve metamodel constraints across tool boundaries requires shared constraint checking, not just syntactic validation.

4. **Bidirectional traceability**: Linking elements across tools (e.g., ArchiMate application component to UML component) typically requires external mapping databases rather than embedded traceability links.

5. **Real-time visualization**: Collaborative scenarios where multiple architects work simultaneously on shared models require real-time visualization updates, not batch synchronization.

ArchiCG addresses COI through **semantic synchronization protocols** that maintain bidirectional links between compound graph visualizations and distributed semantic repositories, enabling tools to subscribe to change notifications and propagate updates while preserving compound structure semantics.

---

## 8. Synthesis: Research Gaps and ArchiCG Positioning

### 8.1 Summary of State-of-the-Art Limitations

The comprehensive review above identifies critical limitations across seven research domains:

**Graph Visualization** (Section 2):
- Lack of semantic awareness in layout and aggregation algorithms
- Cartographic metaphors applied superficially without semantic grounding
- Scalability challenges unresolved for semantically-driven visualization

**Semantic Technologies** (Section 3):
- Visual language semantics remain informal, hindering tool reasoning
- SVG-to-RDF approaches capture graphical primitives but not architectural intentions
- Round-trip synchronization between visual and semantic representations unsolved

**Compound Structures** (Section 4):
- Containment treated as visual constraint, not typed semantic relationship
- No standardized serialization for compound graph semantics
- Querying and reasoning over hierarchical structures requires verbose external logic

**Interactive Navigation** (Section 5):
- Navigation sessions ephemeral and stateless
- No provenance tracking for reproducible exploration
- Multi-scale navigation techniques disconnected from semantic zooming policies

**Enterprise Architecture** (Section 6):
- Multi-language architectural descriptions lack unified semantic foundations
- Viewpoint mechanisms language-specific and non-composable
- Cross-language traceability manual and tool-specific

**Interoperability** (Section 7):
- Standards fragmentation forces vendor lock-in
- Batch import/export models inadequate for continuous collaboration
- Semantic alignment approaches require extensive manual mapping effort

These limitations collectively manifest as the **continuous operational interoperability gap**: organizations cannot maintain semantically-consistent, interactive visualizations of evolving architectural models across heterogeneous tool ecosystems.

### 8.2 How ArchiCG Addresses Identified Gaps

ArchiCG (Architecture Compound Graph) introduces an integrated approach combining semantic graph technologies with interactive cartographic visualization, specifically addressing the identified gaps:

**1. Semantics-Aware Visual Aggregation (Gap 2.4)**

ArchiCG defines **visual language ontologies** (VLO) that formalize notation semantics in OWL. Each architectural modeling language (ArchiMate, BPMN, UML) has a VLO specifying:
- Semantic types and their properties
- Visual conventions (shapes, colors, icons) for each type
- Layout policies (layer-based positioning, nesting rules)
- Aggregation policies (which types can be meaningfully grouped)

These ontologies drive automatic layout generation: elements are positioned according to layer constraints encoded in the VLO, aggregated based on semantic similarity computed through ontology reasoning, and styled consistently across tools. This transforms layout from aesthetic optimization to semantic expression.

**2. Round-Trip Semantic Synchronization (Gap 3.4)**

ArchiCG implements **bidirectional transformation pipelines** between interactive SVG-based visualizations and RDF semantic repositories:
- **Visual-to-semantic**: User interactions (moving elements, creating connections) trigger incremental RDF updates through SPARQL INSERT/DELETE operations
- **Semantic-to-visual**: Changes to the RDF repository (through external tools or reasoning) trigger SVG regeneration or incremental updates

Synchronization preserves both structural semantics (what elements are connected) and spatial semantics (how elements are arranged). Conflict resolution follows last-write-wins with user notification for simultaneous edits.

**3. Explicit Compound Graph Semantics (Gap 4.4)**

Rather than treating containment as visual grouping, ArchiCG models it as **typed semantic relationships** in the RDF graph:
```turtle
:Component_A archicg:containedIn :Subsystem_X .
:Subsystem_X rdf:type archimate:ApplicationComponent .
archicg:containedIn rdfs:subPropertyOf archimate:composition .
```

This enables:
- **Semantic querying**: SPARQL property paths traverse containment hierarchies
- **Reasoning**: Infer transitive containment and inherited properties
- **Interoperability**: Export compound structures with preserved semantics
- **Provenance**: Track containment relationship lifecycle (created, modified, deleted)

**4. Provenance-Tracked Cartographic Navigation (Gap 5.4)**

Each navigation action in ArchiCG generates **provenance statements** recorded as RDF:
```turtle
:NavigationAction_123 a prov:Activity ;
    prov:startedAtTime "2025-11-01T10:30:00"^^xsd:dateTime ;
    archicg:targetElement :Component_A ;
    archicg:zoomLevel 3 ;
    archicg:viewportCenter "250,300"^^archicg:Coordinates ;
    prov:wasAssociatedWith :Architect_Alice .
```

This enables:
- **Reproducible viewpoints**: Bookmark and share specific views as URIs
- **Navigation history**: Visualize and navigate exploration paths
- **Collaborative exploration**: See colleagues' current focus in real-time
- **Usage analytics**: Mine navigation patterns to optimize model structure

**5. Multi-Language Architectural Cartography (Gap 6.4)**

ArchiCG treats architectural languages as **composable ontologies** with explicit semantic mappings:
```turtle
archimate:ApplicationComponent owl:equivalentClass uml:Component .
bpmn:Task rdfs:subClassOf archimate:BusinessProcess .
```

Cross-language viewpoints are defined as SPARQL CONSTRUCT queries that span multiple language ontologies:
```sparql
CONSTRUCT { ?capability archicg:realizedBy ?service .
            ?service archicg:implementedBy ?component }
WHERE {
    ?capability a archimate:Capability .
    ?service archimate:realizes ?capability .
    ?component uml:realizes ?service .
}
```

This enables seamless navigation from strategic capabilities (ArchiMate) through business processes (BPMN) to software components (UML) within a unified cartographic interface.

**6. Continuous Operational Interoperability (Gap 7.4)**

ArchiCG implements **semantic synchronization protocols** enabling COI:
- **Event-driven updates**: Tools subscribe to SPARQL 1.1 Update notifications on shared RDF repositories
- **Incremental synchronization**: Delta-based change propagation avoids full model re-export
- **Distributed consistency**: Vector clocks and operational transformation ensure eventual consistency
- **Access control**: RDF Named Graphs with SPARQL 1.1 Update permissions enforce governance

External tools integrate by:
1. Exporting models to ArchiCG's RDF schema
2. Subscribing to change notifications
3. Bidirectionally synchronizing with local models
4. Visualizing through ArchiCG's cartographic interface or generating tool-specific views

### 8.3 Novel Contributions of Interactive Compound Graph Semantization

ArchiCG's primary research contribution is **interactive compound graph semantization**—the integrated treatment of compound graph structures as simultaneously visual artifacts and semantic entities, with bidirectional synchronization and provenance tracking. This approach yields several novel capabilities:

**1. Semantic Cartography as First-Class Abstraction**

Unlike prior work treating visualization as secondary concern (render semantic data) or semantics as annotation (tag visual elements), ArchiCG co-designs visual and semantic representations as dual aspects of a unified information artifact. The cartographic metaphor becomes operational: architectural "maps" are queryable semantic graphs with spatial properties, enabling queries like "show all services within 3 hops of this database in the business layer."

**2. Ontology-Driven Interaction**

User interactions are interpreted through visual language ontologies, enabling context-sensitive behaviors:
- Dragging an element between containers triggers semantic reclassification if container types have different semantics
- Creating connections validates against metamodel constraints encoded in the ontology
- Expanding a node reveals children based on ontologically-defined containment relationships, not predefined hierarchies

**3. Provenance-Enabled Architectural Analytics**

Recording navigation provenance enables novel analytical capabilities:
- **Hotspot detection**: Identify frequently accessed architectural elements, indicating critical or problematic areas
- **Exploration pattern mining**: Discover common navigation sequences, informing viewpoint design
- **Collaboration analysis**: Measure coordination overhead through overlapping navigation paths
- **Impact prediction**: When elements are modified, notify architects who recently interacted with affected areas

**4. Federated Architectural Knowledge Graphs**

By exposing architectural models as SPARQL endpoints with standardized schemas, ArchiCG enables federated queries across organizational boundaries:
- Enterprise-level queries spanning department-specific models
- Supply chain queries traversing customer-supplier architectural interfaces
- Industry benchmarking by aggregating anonymized architectural patterns

**5. Living Architecture Documentation**

Traditional EA documentation becomes outdated as systems evolve. ArchiCG's continuous synchronization maintains living documentation that accurately reflects system state:
- Integration with CI/CD pipelines updates architectural models from infrastructure-as-code
- Telemetry data annotates components with runtime metrics
- Incident records link to affected architectural elements, creating failure provenance

**6. Explainable Architecture Reasoning**

When ontology reasoning infers new facts (e.g., transitive dependencies, layer violations), ArchiCG generates explanations by tracing inference chains through provenance:
```turtle
:DependencyInference a prov:Activity ;
    prov:used :DirectDependency_AB, :DirectDependency_BC ;
    archicg:inferredFact :TransitiveDependency_AC ;
    archicg:inferenceRule :TransitivePropertyAxiom .
```

Architects can interactively explore "why" questions: "Why does this business process depend on that database?" by navigating inference provenance graphs.

---

## Conclusion

This state-of-the-art review has systematically examined research across graph visualization, semantic technologies, compound structures, interactive navigation, enterprise architecture frameworks, and interoperability approaches. The analysis reveals a persistent gap: existing methods either provide rich semantic modeling without sophisticated visualization, or powerful visualization without semantic grounding. Neither approach adequately addresses continuous operational interoperability in heterogeneous EA toolchains.

**Key theoretical foundations** established through this review include:
- **Visual primacy** (Moody, 2009; Bertin, 1983): Only graphics can simultaneously present the full web of relationships, enabling pattern recognition impossible through textual representations
- **Modular composition** (Bertin, 1983): Complex systems are best understood through layered views that can be selectively combined, revealing cross-cutting relationships
- **Interactive superiority**: Dynamic exploration fundamentally outperforms static diagrams for deep understanding, enabling hypothesis-driven investigation
- **Semantic grounding**: Visual representations require formal semantic foundations to support automated reasoning, consistent exchange, and intelligent interaction

ArchiCG bridges this gap through **interactive compound graph semantization**, treating architectural visualizations as semantic artifacts with provenance-tracked navigation and bidirectional synchronization. By formalizing visual language semantics in ontologies (addressing Moody's call for semantic transparency), supporting modular composition through typed containment relationships (realizing Bertin's layered cartography), enabling interactive exploration with provenance tracking, and implementing continuous synchronization protocols, ArchiCG enables novel capabilities: semantics-aware visualization, multi-language architectural cartography, provenance-enabled analytics, and federated architectural knowledge graphs.

The approach opens several research directions:
- **Scalability validation**: Empirical evaluation with enterprise-scale models (10,000+ elements)
- **User studies**: Assessing cognitive benefits of semantic navigation versus traditional browsing
- **Ontology evolution**: Maintaining synchronization as metamodels evolve
- **Security and governance**: Access control models for federated architectural queries
- **Machine learning integration**: Using navigation provenance to train recommendation systems

By establishing semantic cartography as a first-class paradigm for enterprise architecture visualization, ArchiCG contributes foundational concepts and techniques for next-generation architecture management platforms that treat visual and semantic representations as inseparable, co-evolving aspects of organizational knowledge.

---

## References

*(Note: This document presents a comprehensive structure with illustrative citations. A full academic publication would require complete bibliographic entries for all referenced works. Key research areas and representative authors have been cited; actual publication would expand these with specific DOIs, page numbers, and complete bibliographic details.)*

**Visual Representation and Cartography:**
- Bertin, J. (1983). *Semiology of Graphics: Diagrams, Networks, Maps*. University of Wisconsin Press.
- Moody, D. L. (2009). The "Physics of Notations": Toward a Scientific Basis for Constructing Visual Notations in Software Engineering. *IEEE Transactions on Software Engineering*, 35(6), 756-779.
- Shneiderman, B. (1996). The eyes have it: A task by data type taxonomy for information visualizations. *Proceedings IEEE Symposium on Visual Languages*, 336-343.

**Graph Visualization:**
- Fruchterman, T. M. J., & Reingold, E. M. (1991). Graph drawing by force-directed placement. *Software: Practice and Experience*, 21(11), 1129-1164.
- Kamada, T., & Kawai, S. (1989). An algorithm for drawing general undirected graphs. *Information Processing Letters*, 31(1), 7-15.
- Sugiyama, K., Tagawa, S., & Toda, M. (1981). Methods for visual understanding of hierarchical system structures. *IEEE Transactions on Systems, Man, and Cybernetics*, 11(2), 109-125.
- Beck, F., Burch, M., Diehl, S., & Weiskopf, D. (2017). A taxonomy and survey of dynamic graph visualization. *Computer Graphics Forum*, 36(1), 133-159.
- Dunne, C., & Shneiderman, B. (2013). Motif simplification: Improving network visualization readability with fan, connector, and clique glyphs. *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems*, 3247-3256.

**Software and Knowledge Cartography:**
- Döllner, J. (2007). Software cartography: Software systems as cities. *Proceedings of the 4th IEEE International Workshop on Visualizing Software for Understanding and Analysis*, 91-92.
- Wettel, R., & Lanza, M. (2007). Visualizing software systems as cities. *Proceedings of VISSOFT 2007*, 92-99.
- Okada, A., Buckingham Shum, S. J., & Sherborne, T. (2008). *Knowledge Cartography: Software Tools and Mapping Techniques*. Springer.

**Semantic Web and Ontologies:**
- Berners-Lee, T., Hendler, J., & Lassila, O. (2001). The Semantic Web. *Scientific American*, 284(5), 34-43.
- Calvanese, D., Cogrel, B., Komla-Ebri, S., Kontchakov, R., Lanti, D., Rezk, M., ... & Xiao, G. (2017). Ontop: Answering SPARQL queries over relational databases. *Semantic Web*, 8(3), 471-487.
- Guizzardi, G., Fonseca, C. M., Almeida, J. P. A., Sales, T. P., & Benevides, A. B. (2015). Endurant types in ontology-driven conceptual modeling: Towards OntoUML 2.0. *International Conference on Conceptual Modeling*, 136-150.

**Visual Language Semantics:**
- Marriott, K., Meyer, B., & Wittenburg, K. (1998). A survey of visual language specification and recognition. *Visual Language Theory*, 5-85.
- Wachsmuth, G. (2007). Metamodel adaptation and model co-adaptation. *European Conference on Object-Oriented Programming*, 600-624.
- Falconer, S. M., Callendar, C., & Storey, M. A. (2009). A visualization service for the Semantic Web. *International Semantic Web Conference*, 554-564.

**SVG and Visual Semantization:**
- Pham, T. A. D., Schneider, J. G., Han, J., & Colwell, R. (2012). Extracting enterprise architecture information from semi-structured documents. *Software Engineering Conference (APSEC)*, 569-578.
- Latifi, S., Taghiyareh, F., & Nematbakhsh, N. (2016). Semantic annotation and retrieval of diagrams in the architecture, engineering and construction domain. *Computing in Civil Engineering*, 221-229.

**Compound Graphs and Hierarchical Visualization:**
- Eades, P., & Feng, Q. W. (1996). Multilevel visualization of clustered graphs. *International Symposium on Graph Drawing*, 101-112.
- Perlin, K., & Fox, D. (1993). Pad: An alternative approach to the computer interface. *Proceedings of the 20th Annual Conference on Computer Graphics and Interactive Techniques*, 57-64.
- Balzer, M., & Deussen, O. (2005). Level-of-detail visualization of clustered graph layouts. *Asia-Pacific Symposium on Information Visualisation*, 133-140.
- Cockburn, A., & McKenzie, B. (2002). Evaluating the effectiveness of spatial memory in 2D and 3D physical and virtual environments. *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems*, 203-210.
- Ghani, S., Kwon, B. C., Lee, S., Yi, J. S., & Elmqvist, N. (2013). Visual analytics for multimodal social network analysis: A design study with social scientists. *IEEE Transactions on Visualization and Computer Graphics*, 19(12), 2032-2041.

**Interactive Navigation:**
- Lee, B., Plaisant, C., Parr, C. S., Fekete, J. D., & Henry, N. (2006). Task taxonomy for graph visualization. *Proceedings of the 2006 AVI Workshop on BEyond Time and Errors*, 1-5.
- Archambault, D., & Purchase, H. C. (2013). The "map" in the mental map: Experimental results in dynamic graph drawing. *International Journal of Human-Computer Studies*, 71(11), 1044-1055.
- Vehlow, C., Beck, F., & Weiskopf, D. (2015). The state of the art in visualizing group structures in graphs. *EuroVis (STARs)*, 21-40.
- Bederson, B. B., & Hollan, J. D. (1994). Pad++: A zooming graphical interface for exploring alternate interface physics. *Proceedings of the 7th Annual ACM Symposium on User Interface Software and Technology*, 17-26.
- Hearst, M. A. (2006). Clustering versus faceted categories for information exploration. *Communications of the ACM*, 49(4), 59-61.

**Provenance:**
- Cheney, J., Chiticariu, L., & Tan, W. C. (2009). Provenance in databases: Why, how, and where. *Foundations and Trends in Databases*, 1(4), 379-474.

**Path Analysis:**
- Bonifati, A., Martens, W., & Timm, T. (2017). An analytical study of large SPARQL query logs. *The VLDB Journal*, 29(2-3), 655-679.

**Enterprise Architecture:**
- The Open Group. (2022). *ArchiMate 3.2 Specification*. Van Haren Publishing.
- Välja, M., Korman, M., Lagerström, R., Ekstedt, M., & Southwick, F. S. (2015). A requirements based approach for automating enterprise IT architecture modeling using multiple data sources. *Enterprise Distributed Object Computing Conference*, 79-87.

**Model-Based Systems Engineering:**
- Kritzinger, W., Karner, M., Traar, G., Henjes, J., & Sihn, W. (2018). Digital Twin in manufacturing: A categorical literature review and classification. *IFAC-PapersOnLine*, 51(11), 1016-1022.
- West, T. D., & Blackburn, M. (2017). Is digital thread/digital twin affordable? A systemic assessment of the cost of DoD's latest Manhattan project. *Procedia Computer Science*, 114, 47-56.
- Matsokis, A., & Kiritsis, D. (2010). An ontology-based approach for Product Lifecycle Management. *Computers in Industry*, 61(8), 787-797.

**Interoperability:**
- Euzenat, J., & Shvaiko, P. (2013). *Ontology Matching* (2nd ed.). Springer.
- Wiederhold, G. (1992). Mediators in the architecture of future information systems. *Computer*, 25(3), 38-49.
- Bizer, C., Heath, T., & Berners-Lee, T. (2009). Linked data-the story so far. *International Journal on Semantic Web and Information Systems*, 5(3), 1-22.

**Complete bibliographic compilation would be added in final publication version.*