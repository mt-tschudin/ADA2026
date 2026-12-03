# ADA — Lecture 12: Handling Network Data

**Course:** Applied Data Analysis (CS-401), EPFL  
**Lecturer:** Robert West  
**Date:** 2 December 2026  
**Source:** *Handling network data*, Lecture 12 (52-slide PDF)

> **Central idea:** Many datasets are not just collections of independent rows: their entities are **connected**. Graphs make those relationships explicit. The lecture explains how to represent graphs, recognize common structures in real networks, and quantify different kinds of node importance.

---

## 1. From tables to graphs

A flat table describes entities individually; a **network** also describes the relationships between them.

For example, a `People` table stores people's attributes, while a `Marriages` table connects pairs of people. We can represent the combined information as a **graph**:

$$
\boxed{G=(V,E)}
$$

- **Nodes / vertices ($V$):** entities, e.g. people, websites, proteins.
- **Edges / links ($E$):** relationships, e.g. friendship, hyperlinks, interactions.

A **network** refers to the real-world system; a **graph** is its mathematical abstraction. The terms are often used interchangeably.

**Important modeling question:** Just because two entities *can* be linked does not mean the resulting edges capture a meaningful real-world relationship.

The lecture covers four parts: **graph types**, **computer representations**, **properties of real-world networks**, and **node importance (centrality)**.

---

## 2. Graph types and degree

### Undirected vs. directed graphs

- **Undirected graph:** an edge has no direction. If $A$ is connected to $B$, then $B$ is connected to $A$ (e.g. an undirected collaboration network).
- **Directed graph:** an edge has a direction, $A\rightarrow B$, which does *not* imply $B\rightarrow A$ (e.g. hyperlinks or social-media follows).

**Node degree** $k_i$ is the number of edges incident to node $i$ in an undirected graph. In a directed graph, distinguish:

- **In-degree** $k_i^{\mathrm{in}}$: incoming edges.
- **Out-degree** $k_i^{\mathrm{out}}$: outgoing edges.
- **Total degree:** $k_i^{\mathrm{in}}+k_i^{\mathrm{out}}$.

For an undirected graph with $N=|V|$ nodes and $E=|E|$ edges:

$$
\boxed{\bar{k}=\frac{1}{N}\sum_{i=1}^{N}k_i=\frac{2E}{N}}
$$

**Why the factor 2?** Every undirected edge contributes to the degree of *both* endpoints. In directed graphs, the average in-degree and average out-degree are each $E/N$.

### Weighted graphs

An edge can have a **weight** describing intensity, distance, cost, or frequency (e.g. the number of collaborations). A weighted graph keeps information that a simple present/absent edge would lose.

### Bipartite graphs and projections

In a **bipartite graph**, nodes belong to two disjoint sets $U$ and $V$; edges only connect a node in $U$ to one in $V$.

Examples: authors–papers, actors–movies, users–movies, recipes–ingredients.

A **projection** creates a graph containing only one side:

- Author–paper network $\rightarrow$ **author collaboration graph**: connect authors who share a paper.
- User–movie network $\rightarrow$ **movie co-rating graph**: connect movies rated by the same users.

**Caution:** Projection changes the meaning of edges and can create dense connections from a single highly shared item. Interpret the projected network accordingly.

---

## 3. How computers store graphs

### Adjacency matrix

For $N$ nodes, the adjacency matrix is $A\in\mathbb{R}^{N\times N}$, with

$$
A_{ij}=\begin{cases}
1 & \text{if there is an edge }i\rightarrow j,\\
0 & \text{otherwise.}
\end{cases}
$$

For undirected graphs, $A$ is **symmetric**: $A_{ij}=A_{ji}$. For a directed graph it need not be symmetric. With weights, entries can hold edge weights instead of just 0 or 1.

### Edge list vs. adjacency list

| Representation | What is stored? | Main advantage | Main limitation |
|---|---|---|---|
| **Adjacency matrix** | Full $N\times N$ table | Fast edge lookups | $O(N^2)$ dense storage |
| **Edge list** | Pairs such as `(source, target)` | Compact and simple | Finding all neighbors may require scanning |
| **Adjacency list** | For every node, its neighbors | Efficient neighbor access in sparse networks | Less convenient for some matrix operations |

Most real networks are **sparse** (far fewer than $N^2$ possible links are present), so adjacency lists and sparse matrices are often preferable. Adjacency lists use roughly $O(N+E)$ space.

**Python libraries from the slides:** `networkx` is convenient for small graphs; `NetworKit`, `SNAP`, `igraph`, and `graph-tool` are more appropriate when speed on large graphs matters.

---

## 4. Common properties of real-world networks

The notable observation is that very different networks—social, biological, information, and infrastructure networks—often share structural patterns.

### 4.1 Sparsity and skewed degrees

Usually each node connects to only a small fraction of the network:

$$
k_i\ll N.
$$

However, **not all nodes have similar degrees**. A few hubs may be connected to far more nodes than most others.

The **degree distribution** is

$$
\boxed{P(k)=\frac{N_k}{N}}
$$

where $N_k$ is the number of nodes with degree exactly $k$.

A normal (linear-axis) histogram may hide the rare, high-degree tail. **Logarithmic axes** can make the structure easier to inspect, as shown by the slide comparing linear and log–log representations (slide 31).

**Remember:** A skewed distribution is not automatically an exact power law. We should inspect the empirical distribution rather than assume one.

### 4.2 Triadic closure and clustering coefficient

**Triadic closure:** “A friend of my friend is my friend.” In many social networks, two people who share a friend are especially likely to become connected.

For node $i$, the **local clustering coefficient** measures how strongly its neighbors are connected to *each other*:

$$
\boxed{C_i=\frac{\text{edges among neighbors of }i}
{\binom{k_i}{2}}}
\qquad (k_i\ge 2)
$$

Since

$$
\binom{k_i}{2}=\frac{k_i(k_i-1)}{2},
$$

we can calculate how many possible neighbor–neighbor connections exist.

**Slide example:** Node $A$ has four neighbors, but only one edge among these neighbors:

$$
C_A=\frac{1}{4\cdot3/2}=\boxed{\frac{1}{6}}.
$$

- $C_i\approx1$: almost all neighbors know each other.
- $C_i\approx0$: neighbors are mostly unconnected.

For degree 0 or 1, there is no possible pair of distinct neighbors; a common software convention is to set $C_i=0$.

### 4.3 Communities, strong ties, and weak ties

Triadic closure contributes to **communities**: densely connected groups with fewer edges to other groups.

- **Strong ties** are often found inside a community.
- **Weak ties** can connect otherwise separate communities, bridging **structural holes**.

A weak tie may therefore be extremely valuable for accessing new information even if the relationship itself is not especially strong (Granovetter's *strength of weak ties*).

The community diagram on slide 34 highlights another important fact: **communities can overlap**. A person can belong to school, sports, workplace, and friendship communities simultaneously.

### 4.4 Short paths and navigability

The **shortest-path distance** $d(i,j)$ is the minimum number of edges needed to travel from $i$ to $j$ in an unweighted network.

Milgram's small-world experiment is associated with **six degrees of separation**: among the 64 chains that successfully reached the target, the average was about **6.2 steps** (slides 36–37).

But the lecture makes a subtler point:

> The surprising property is not merely that short paths **exist**. It is that people can often **discover** them using local knowledge, without knowing the entire network.

This is **navigability**, illustrated by passing a letter through acquaintances or navigating hyperlinks in Wikispeedia.

### 4.5 Homophily vs. influence

**Homophily:** Similar people tend to form connections (“birds of a feather flock together”). **Heterophily** describes a preference for connecting to different people.

Suppose friends exhibit similar health behaviors. There are at least two possible explanations:

- **Influence:** A person's behavior changes because of their friends.
- **Homophily:** People with similar existing behaviors are more likely to become friends.

This connects to ADA's causal-inference lectures: **observed similarity among connected people does not, by itself, establish influence**.

---

## 5. Measuring node importance: centrality

The lecture's final section asks what makes a node **important**. Each centrality measure maps a node to a score $C(i)$, but different measures represent different ideas of importance.

### Degree centrality: how many direct connections?

$$
\boxed{C_{\mathrm{degree}}(i)=k_i}
$$

Nodes with many neighbors receive high scores. This is simple, but can be manipulated: thousands of low-quality or fake followers still count as neighbors.

### Closeness centrality: how easy is the node to reach?

Define **farness** as the total shortest-path distance from the other nodes to $i$. The slide uses its reciprocal:

$$
\boxed{C_{\mathrm{close}}(i)=\frac{1}{\sum_{j\ne i}d(j,i)}}
$$

A node with small total distances has high closeness and is easily reached from across the network.

**Problem:** Disconnected nodes have infinite distance. Standard closeness is therefore problematic for disconnected graphs.

A related measure, **harmonic centrality**, switches the sum and reciprocal:

$$
\boxed{C_{\mathrm{harm}}(i)=\sum_{j\ne i}\frac{1}{d(j,i)}}
$$

Define $1/\infty=0$, so unreachable nodes contribute zero and the measure works with disconnected graphs.

### Betweenness centrality: who bridges shortest paths?

For endpoints $s,t$, let $\sigma_{st}$ be the number of shortest paths between them and $\sigma_{st}(i)$ the number of those paths passing through $i$ (as an internal node).

$$
\boxed{C_{\mathrm{between}}(i)\propto
\sum_{s\ne i\ne t}\frac{\sigma_{st}(i)}{\sigma_{st}}}
$$

The lecture describes averaging the fractions across pairs; conventions differ in the normalization factor.

**Intuition:** Someone who connects two separate communities can have high betweenness even with relatively few direct neighbors. This is a *bridge* measure, but computing it can be expensive.

### Katz centrality: count indirect connections too

Degree considers only direct neighbors. **Katz centrality** also gives credit for connections reached through longer walks, while discounting longer routes:

$$
\boxed{C_{\mathrm{Katz}}(i)=
\sum_{k=1}^{\infty}\alpha^k\sum_j(A^k)_{ji}}
$$

Here, $(A^k)_{ji}$ counts length-$k$ walks from $j$ to $i$, and $\alpha$ reduces the contribution of long walks (chosen sufficiently small for convergence).

**Intuition:** Connections to the broader network matter, not just immediate neighbors.

### PageRank: being linked by important nodes

PageRank is recursive: a node is important if **important nodes link to it**. A link from a node with many outgoing links distributes its contribution across those links.

The core update from the slides is

$$
\boxed{x_i=\sum_{j\rightarrow i}\frac{x_j}{L(j)}}
$$

where $x_j$ is node $j$'s score and $L(j)$ its out-degree.

In matrix notation:

$$
\boxed{\mathbf{x}=M\mathbf{x}}
$$

So $\mathbf{x}$ is an **eigenvector** with eigenvalue 1 of the appropriate transition matrix $M$.

**Random-walk interpretation:** Imagine a user repeatedly following outgoing links at random. At long times, PageRank describes the fraction of time this random walker spends at each node (under the appropriate Markov-chain assumptions). Practical PageRank implementations add adjustments such as teleportation and handling nodes without outgoing links.

PageRank became a foundational component of early Web search.

---

## 6. How to choose a centrality measure

| Measure | Main question | Illustrative use |
|---|---|---|
| **Degree** | How many direct connections? | Popularity / local reach |
| **Closeness** | How near is a node to all others? | Fast access to a network |
| **Harmonic** | How reachable is it, including disconnected graphs? | Accessibility with unreachable nodes |
| **Betweenness** | How many shortest routes pass through it? | Bridges and bottlenecks |
| **Katz** | How many direct and indirect connections lead to it? | Broader connectivity |
| **PageRank** | How much importance flows in from important sources? | Web-page or citation importance |

**No single score is universally best.** For example, a high-degree hub is not necessarily the best bridge between communities, and a node with modest degree may have high PageRank if its in-links come from influential nodes.

---

## 7. Mini worked example

Consider an undirected network with edges:

```text
A ---- B
 \    /
   C ---- D
```

The edge set is

$$
E=\{(A,B),(A,C),(B,C),(C,D)\}.
$$

The graph has $N=4$ nodes and $E=4$ edges.

- Degrees: $k_A=2$, $k_B=2$, $k_C=3$, $k_D=1$.
- Average degree: $\bar{k}=2E/N=8/4=\boxed{2}$.
- Node $C$ has neighbors $A$, $B$, $D$; only $A$ and $B$ are connected to each other.
- Therefore $C_C=1/\binom{3}{2}=\boxed{1/3}$.
- Node $C$ is also a **bridge** to $D$: every path from $D$ to $A$ or $B$ passes through $C$, giving it substantial betweenness.

The example illustrates why **degree**, **clustering**, and **betweenness** measure different properties of the *same* node.

---

## Quick revision checklist

1. What do **nodes** and **edges** represent, and when is a graph meaningful?
2. How do **directed**, **weighted**, and **bipartite** graphs differ? What does a bipartite **projection** do?
3. Why does the average degree of an undirected graph equal $2E/N$?
4. What is the difference between an **adjacency matrix**, **edge list**, and **adjacency list**?
5. What does a **skewed degree distribution** imply, and why plot it with logarithmic axes?
6. How do you calculate the **clustering coefficient** of a node?
7. Why can **weak ties** be important? Why can communities overlap?
8. What is the difference between short paths **existing** and being **navigable**?
9. How do **homophily** and **influence** differ?
10. Which centrality would you choose to find a **hub**, a **bridge**, an **easily reachable node**, or an **important page**?

### Five takeaways

1. **Networks require studying relationships, not just individual observations.**
2. **Most real networks are sparse but highly heterogeneous:** a few hubs often coexist with many low-degree nodes.
3. **Triadic closure creates clustering and communities**, while weak ties connect communities.
4. **Short paths and navigability** help explain the small-world phenomenon.
5. **Centrality has multiple meanings**: number of neighbors, reachability, bridging, indirect connectedness, or incoming importance.

---

*Prepared from the uploaded Lecture 12 PDF (2 December 2026). Includes the main slide concepts, with small explanatory examples and implementation clarifications; speaker notes from the linked Google Slides presentation were not accessible in this session.*
