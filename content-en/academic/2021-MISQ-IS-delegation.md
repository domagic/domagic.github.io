---
title: "The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts"
slug: is-delegation
type: academic
tags: [is-delegation|IS Delegation, agentic-is|Agentic IS, theoretical-framework|Theoretical Framework, is-use|IS Use, paper-notes|Paper Notes]
date: 2026-12-08T13:50:22.000Z
visibility: public
status: published
summary: "Baird and Maruping develop a framework of IS delegation that decomposes task division between human agents and agentic IS artifacts into appraisal, distribution, and coordination. Drawing on actor, task, context and outcome attributes, the framework explains delegation in both directions and offers five modeling guidelines illustrated by surgical assistance and open-source code review cases."
authors: [Aaron Baird, Likoebe M. Maruping]
venue: MIS Quarterly
year: 2021
---

# The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts

**Table 1. Publication details**

| Field | Details |
|---|---|
| Title | The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts |
| Authors | Aaron Baird and Likoebe M. Maruping |
| Publication | MIS Quarterly, 45(1), 315-341 (March 2021) |
| Special issue | Next Generation IS Theories |
| Keywords | IS delegation, delegation, theoretical framework, IS use, IS artifacts, agency, agentic IS artifacts |
| DOI | [10.25300/MISQ/2021/15882](https://doi.org/10.25300/MISQ/2021/15882) |

![Figure 1. First page of the MIS Quarterly publication](assets/2021-MISQ-IS-delegation/figure-01.png)

**Figure 1. First page of the MIS Quarterly publication**

## 1. Research phenomenon

A livestream shopper looking for a garment in the right size can inspect product information or ask a shopping assistant to screen products. If the assistant can exclude items independently using budget, fit, and return criteria, it makes part of the screening decision. If the size chart conflicts with the product description, the assistant may ask the shopper to verify the disputed information before it proceeds. Who makes a decision, who may override it, and who handles exceptions can change as the task unfolds.

Information systems (IS) use research explains why people use systems and how they apply them to accomplish goals. Describing the interaction as use can leave the division of work unspecified. Two shoppers may both use the assistant while granting it different degrees of discretion. Baird and Maruping use **IS delegation** to explain how rights and responsibilities are allocated in these interactions.

## 2. Research question and theoretical design

The central question is **when humans and systems delegate to one another, which rights and responsibilities they transfer, and how they coordinate action toward a desired outcome**.

The unit of analysis is the **dyad between a human agent and an agentic IS artifact**. Delegation involves the transfer of task execution rights and responsibilities or responsibility for an outcome. The **delegator** initiates the transfer, and the **proxy** takes on the delegated rights or responsibilities. A shopper can be the delegator when assigning product screening to an assistant and the proxy if the assistant subsequently assigns an exception check to the shopper. Each role is defined with reference to the focal task.

The authors draw on three research streams to explain how delegation occurs. Advice giving and taking informs how agents appraise expertise, risks, and benefits. Work on algorithm perceptions informs how people evaluate algorithmic capabilities and retain control. Research on delegation decision-making explains transfers of rights and responsibilities and the management of interdependent actions. The synthesis yields three mechanisms, which the authors call appraisal, distribution, and coordination. The authors use two conceptual examples to demonstrate how the framework can generate testable research models.

## 3. What makes an IS artifact agentic

**Agency** concerns an agent's capacity for goal-directed action in a given task and situation. An **artifact** is a designed technical object. In this paper, an **agentic IS artifact** is a software-based artifact that perceives and acts in its environment and can make rational, autonomous decisions relevant to its design objectives. The scope of its autonomy depends on the task. It occupies an agent's role in the framework when it delegates to another agent or accepts delegated rights and responsibilities.

The four archetypes form a continuum of agency. A single application may exhibit different archetypes across functions. A shopping assistant can respond to a direct query, proactively anticipate a need, or exercise the discretion to choose an action within the authority it has been granted. The focal task and the actual decision-making latitude determine how to characterize the artifact.

**Table 2. Four archetypes of agentic IS artifacts**

| Archetype | Action logic | Illustration |
|---|---|---|
| Reflexive | Responds to immediate stimuli using a predefined model. | A voice assistant responds to a query. |
| Supervisory | Monitors progress or deviation and suggests or makes corrections. | A guidance system flags deviations from a procedure. |
| Anticipatory | Uses a model to anticipate needs and proactively provides assistance. | An artifact compiles relevant digital content without a specific request. |
| Prescriptive | Takes over part of process or outcome decision-making by prescribing or taking action. | An autonomous vehicle selects and executes driving actions. |

## 4. The delegation framework at a glance

![Figure 2. Theoretical framework of IS delegation](assets/2021-MISQ-IS-delegation/figure-02.png)

**Figure 2. Theoretical framework of IS delegation**

Start with the two boxes on the sides of Figure 2. Both the human agent and the artifact have endowments, preferences, and roles. The central box contains the mechanisms through which they appraise one another, allocate rights and responsibilities, and coordinate their actions. Below it, agents contribute to a task that may yield goal attainment, progress, or failure. The bottom arrows show how the outcome can inform later delegation. The dashed border places the entire process within a situation shaped by external incentives and complexity.

### 4.1 Which attributes matter for delegation

**Endowments** comprise assets and capabilities. A shopper knows how they prefer clothes to fit, while an assistant can quickly compare product, delivery, and return information. **Preferences** are expressed in goals and decision models. A shopper may prioritize fit, while the assistant's decision model specifies how to trade off fit, price, and delivery time. **Roles** concern the rights and responsibilities assigned for the focal task. For instance, an assistant can have discretion to screen products while the shopper retains approval of the purchase. An artifact's rights in this framework are permissions conferred by design or rules.

Tasks differ in their **action requirements**, **complexity**, and **decomposability**. Shopping can be decomposed into gathering information, comparing options, and confirming a purchase. Each stage has distinct action requirements and may be assigned to a different party. **Situational complexity** concerns stability, observability, and controllability in the environment. Comparing prices can be a simple task even when frequent changes to time-limited discounts make its execution harder to coordinate.

### 4.2 What each mechanism explains

![Figure 3. Example constructs and mechanisms in the IS delegation framework](assets/2021-MISQ-IS-delegation/figure-03.png)

**Figure 3. Example constructs and mechanisms in the IS delegation framework**

Figure 3 expands the three mechanisms. In the human-to-system direction, the human can assess confidence and compatibility, transfer decision rights and responsibilities, and monitor progress. In the system-to-human direction, the artifact can assess the human's ability to intervene, transfer responsibility for intervention, and update the human about progress. These are illustrations of how the mechanisms can operate in either direction.

**Table 3. Three delegation mechanisms and the questions they address**

| Mechanism | Question | What to observe |
|---|---|---|
| Appraisal | Is delegation or acceptance appropriate? | Assessments of capabilities, compatibility, costs, risks, and ability to intervene. |
| Distribution | Which rights and responsibilities are transferred or retained? | Scope of authority, transfer, negotiation, and constraints. Arrangements can be explicit or follow established norms. |
| Coordination | How are interdependent actions managed after transfer? | Monitoring, status updates, intervention, and exception handling. Accountability, predictability, and common understanding support coordination. |

In product screening, judging whether the assistant can recognize valid discounts is appraisal. Authorizing it to exclude items above a budget while retaining payment approval is distribution. When the assistant reports inconsistent stock information and the shopper provides information it needs to proceed, that interaction supports coordination. If the system assigns the shopper a stock verification task for which it previously held responsibility, that subtask can also involve delegation from the system to the human.

## 5. Main theoretical claims and illustrative models

The first three modeling guidelines are to specify the task or desired outcome, identify the salient delegation mechanisms, and select relevant agent attributes. Two further guidelines apply according to the research question. They examine situational attributes and trace feedback from outcomes to later delegation. The two examples illustrate an initial decision about whether to delegate and the outcome of delegation once it has occurred.

### 5.1 Willingness to delegate to surgical support

![Figure 4. Conceptual model for willingness to delegate to a surgical support artifact](assets/2021-MISQ-IS-delegation/figure-04.png)

**Figure 4. Conceptual model for willingness to delegate to a surgical support artifact**

The authors focus on optimizing the sequence of surgical steps and providing guidance that can reduce errors. This involves cognitive work and its digital representation. In Figure 4, the surgeon brings procedural knowledge and the ability to perform the operation. The artifact brings procedural knowledge encoded in the system and the ability to monitor progress. The central appraisal includes benefits, risks, liabilities, contingencies such as training, coordination effort, and how execution rights would be distributed. The surgeon must consider what the system can handle and what human intervention may still be required.

The lower half places this assessment in a dynamic, uncertain, and interdependent surgical setting. Progress and observable errors can inform later appraisal. A **variance model** could examine which conditions explain differences in initial willingness to delegate. A **process model** could examine how repeated interactions change confidence, the rights transferred, or the extent of monitoring. These are possibilities for developing a research model.

### 5.2 Effective delegation in open source code review

![Figure 5. Conceptual model for effective delegation in open source code review](assets/2021-MISQ-IS-delegation/figure-05.png)

**Figure 5. Conceptual model for effective delegation in open source code review**

The code review bot is the delegator, and the developer is the proxy. The bot determines whether a submission requires review and then selects an eligible reviewer. A reviewer's prior timeliness and quality, relevant expertise, and current capacity can inform appraisal. Assignment transfers review execution rights and responsibilities. Notification, task monitoring, and status updates connect the assignment to execution.

Figure 5 represents **effective delegation** through review completion, timeliness, and quality. A quick but inadequate review satisfies some criteria and leaves the quality objective unmet. The feedback paths show how the result can change both the reviewer's willingness to accept future assignments and the bot's selection rule if it can learn. The surgical example models why delegation may start, while the code review example models what happens once responsibility has been transferred.

## 6. Technical reading and research applications

### 6.1 Identify bidirectional delegation through changes in responsibility

To identify delegation, specify the task, who held the relevant rights and responsibilities, who took them on, and what changed. If a shopper authorizes an assistant to screen products independently within a budget, the screening discretion moves from the human to the system. When the assistant asks for the shopper's usual size, the question may simply provide an input to the existing task. If the assistant assigns the shopper responsibility for verifying a disputed size and the shopper must make and report the judgment, there is a basis for treating the step as delegation from the system to the human. The direction can alternate within a full shopping journey. At the level of a specific subtask, it can be identified for each transfer.

Use, advice taking, willingness to delegate, and actual delegation can be observed separately. Opening the assistant indicates use. Taking its advice into account before making one's own comparison can indicate advice taking. Authorizing it to screen products within specified limits changes the allocation of task rights. Separating these observations helps locate a change in either the user's appraisal or the actual division of work.

### 6.2 Situational attributes and feedback in livestream shopping

Consider a study of how different delegation rules affect product-fit verification. The study could record which product and return information the assistant can access, which checks it may perform independently, what triggers a human handoff, and whether the shopper can revoke authority. The frequency of product updates and observability of stock levels characterize the situation. Verification accuracy, processing time, exception handoffs, and the next authorization reveal different aspects of performance and feedback. This is an application of the framework.

The companion [note on the livestream shopping assistant field experiment (Chinese)](2025-ISR-AI-assistant-in-online-shopping.md) discusses the behavioral effect of making an assistant available. A delegation study can ask how providing access changes responsibility for discovery, verification, comparison, and final approval. Measuring these responsibilities can connect overall behavioral effects to changes in the division of work.

### 6.3 Extending the dyad to multiple agents

The authors outline three extensions. A **triadic perspective** includes the designer and examines whose objectives the artifact pursues and how the human understands those objectives. A **collective agency perspective on agentic IS platforms** examines how people and systems work together and how re-delegation passes dependencies and risks across participants. A **recipient perspective** examines effects on people who experience the consequences of delegation, including ethical questions.

A livestream platform may set the assistant's optimization objective, a merchant or streamer may provide product information, and the shopper may bear the consequences of a purchase. Specifying rights and responsibilities in the shopper-assistant dyad provides a starting point. Bringing in platform and merchant roles can then explain why the system prioritizes particular actions and who experiences the consequences.

## 7. References

Baird, A., & Maruping, L. M. (2021). The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts. *MIS Quarterly, 45*(1), 315-341. [https://doi.org/10.25300/MISQ/2021/15882](https://doi.org/10.25300/MISQ/2021/15882)
