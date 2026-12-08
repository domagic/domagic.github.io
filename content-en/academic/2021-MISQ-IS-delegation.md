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

**Table 1. Basic paper information**

| Item | Content |
|---|---|
| Original title | The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts |
| Authors | Aaron Baird and Likoebe M. Maruping |
| Publication | MIS Quarterly, 45(1), 315–341 (2021) |
| Special issue | Next Generation IS Theories |
| Keywords | IS delegation, delegation, theoretical framework, IS use, IS artifacts, agency, agentic IS artifacts |
| DOI | [10.25300/MISQ/2021/15882](https://doi.org/10.25300/MISQ/2021/15882) |

![Figure 1. First page of the MIS Quarterly published article](assets/2021-MISQ-IS-delegation/figure-01.png)

**Figure 1. First page of the MIS Quarterly published article (masthead, title and authors)**

## 1. Research background: When does an information system become a participant in a task?

When analysts use a spreadsheet, they typically decide what to calculate, choose how to calculate it, and interpret the results. The system performs the computation, while authority over decisions about the overall task remains largely with the human. Another class of systems can observe task progress, choose actions autonomously within delegated bounds, and ask a human to complete parts of the task when additional information is needed or their processing capacity is exceeded. In such cases, simply recording whether a user opened the system and how often they used it cannot explain who decided the next step, who carried out the task, or when the human had to intervene.

The authors call the latter class **agentic IS artifacts**: software artifacts that can perceive their environment, act, and make decisions within a bounded scope of autonomy in line with design goals. A navigation system in an unfamiliar environment, for example, can replan a route on the basis of real-time information, yet hand judgment back to the human when the destination needs to be confirmed. How much agency a system has must be assessed against its *decision-making latitude* over the specific task.

**Terminology.** *Agentic* describes a system that can act or make decisions on the basis of environmental information within a given task and mandate. Agency is a matter of degree: even rule-governed reactive systems can exercise limited agency. *Artifact*, in the information systems literature, denotes a designed and constructed technical object. The *agentic IS artifacts* examined here are software-based information systems artifacts with relevant autonomous action and decision capabilities. The original text uses *agent* for a party to a delegation relationship, a role a system artifact can assume in a given task. The full term may be shortened to "agentic IS artifact."

This changes a common premise of information systems use (IS use) research. Treating the human as the primary initiator of action helps explain why people adopt technology and how they use it to achieve goals. When systems can also initiate actions, accept tasks, or ask a human to take over, research must also explain how the two parties divide rights and responsibilities within a task. The authors therefore propose the IS delegation framework.

## 2. Research objective and core claims

The paper asks **under what conditions people delegate tasks to systems, under what conditions systems delegate tasks to people, and how the two parties manage this division of labor**. Its basic unit of analysis is the dyad formed by a human agent and an agentic IS artifact. Delegation is defined as the transfer of rights and responsibilities for task execution or expected outcomes to another party. The party initiating the transfer is the delegator; the party receiving it is the proxy. These roles depend on what is transferred at a given moment and can change within a single task.

A complete goal can be composed of multiple delegations. For example, a person delegates the generation and adjustment of candidate routes to a navigation system. When the system cannot determine the arrival point, it can ask the human to confirm it. Once confirmed, the system continues generating routes. There are two directions of delegation here, with different scopes of authority: delegating the *right to plan a route* can leave the *right to choose the destination* and the *right to cancel navigation* with the human. Observing the number of interactions alone cannot reveal this allocation.

**The core contribution is to decompose delegation into three mechanisms — appraisal, distribution, and coordination — and to connect them to the attributes of both parties, the task, the context, and outcomes.** The framework organizes later theoretical modeling. Two conceptual cases illustrate how to select variables and mechanisms; they are concrete demonstrations of the framework, intended to generate testable models.

## 3. Theoretical foundations and conceptual boundaries

### 3.1 How do we determine whether an interaction constitutes delegation?

The authors set three conditions. First, there must be at least two agents. Second, the parties must be connected around a task or an expected outcome. Third, the specific execution, decision, or intervention rights and responsibilities that have transferred must be specified. The framework also limits its boundary to settings in which the system has some relevant autonomy over the task or its goal attainment.

For example, on the same product search interface, a consumer can set criteria and check products one by one, or delegate filtering and ranking to the system and let it generate a candidate list based on budget and needs. The former remains a case of IS use; the latter raises further questions: what filtering latitude does the system have, which decisions does the consumer retain, and who handles the task when filtering fails? A delegation perspective requires specifying **a particular action, a particular right, and the corresponding responsibility**. A single suggestion viewed or a single button clicked is not, by itself, enough to establish the scope of transfer.

### 3.2 Agency as varying degrees of decision-making latitude

**Table 2. Four archetypes of agentic IS artifacts**

| Archetype | Action logic | Representative example |
|---|---|---|
| Reflexive | Responds to direct stimuli according to a given model | A voice assistant answers a query |
| Supervisory | Monitors goal progress or deviation and proposes or implements corrections | Alerts when a workflow departs from prescribed steps |
| Anticipatory | Predicts needs from the environment and models and prepares services proactively | Pre-organizes relevant content from current information |
| Prescriptive | Issues normative courses of action or executes actions within its mandate, replacing part of a process or outcome decision | Autonomously adjusts an investment portfolio or selects driving actions |

The four archetypes are ordered from low to high decision-making latitude. Identifying an archetype requires attention to the function the system performs. The same shopping assistant can behave reflexively when answering a question, and anticipatorily when preparing offers or triggering reminders. If it is further authorized to make purchase decisions about candidates within a budget, the analysis must redefine the scope of action and the conditions for intervention.

### 3.3 How does the framework follow from existing theories?

The authors draw on literatures on IS use, actor–network theory, sociomateriality, agent-based computing, and task–technology fit to define the objects of analysis and their relationships. They then focus on three strands directly relevant to the delegation process: advice-giving and advice-taking research explains how people weigh the benefits and risks of advice; algorithm perception research addresses expectations of algorithmic capability and users' need to retain control; and delegation decision research provides the theoretical basis for transferring rights and responsibilities, monitoring, and coordinating tasks. By mapping constructs to these literatures, the paper organizes dispersed ideas into a framework applicable to concrete settings.

## 4. The theoretical framework at a glance

![Figure 2. Theoretical framework of IS delegation](assets/2021-MISQ-IS-delegation/figure-02.png)

**Figure 2. Theoretical framework of IS delegation**

On the two sides of Figure 2 are the human agent and the agentic system artifact. Each has endowments, preferences, and roles; the bidirectional arrows in the center indicate that the three mechanisms can operate in either direction. The lower part links the actions of both parties to the actual task, and from the task to goal attainment, progress, or failure. The line returning to the parties at the bottom indicates that observed task outcomes can reshape later judgments and delegation arrangements. Contextual attributes in the outer dashed box run through the entire process, such as an organization's performance incentives and whether the task environment is stable.

### 4.1 Three kinds of attributes determine whether each party can take on a task

**Table 3. Components of agents, tasks, context and outcomes**

| Unit | Main attributes | Reading guide |
|---|---|---|
| Human and system | Endowments, preferences, roles | Endowments include assets and capabilities that can be mobilized; preferences are expressed through goals and decision models; roles are defined by the rights and responsibilities currently held or transferred |
| Task | Action requirements, complexity, decomposability | Tasks can require cognitive, digital or physical action; complexity arises from uncertainty, interdependence and change; decomposability determines whether subtasks can be assigned |
| Context | Extrinsic incentives and contextual complexity | Economic rewards and social norms affect participation; stability, observability and controllability shape how the parties judge and intervene |
| Outcomes | Goal attainment, progress or failure | Task completion is only one outcome; quality, efficiency and how the parties capture value created by the task can also be examined |

Both humans and systems can be described with the three actor attributes, though their content differs. A system's endowments can be fast computation, structured data and historical records; a human's can be domain expertise, cross-context judgment and available time. System preferences appear as design goals and model ranking rules, such as prioritizing the fastest completion. Human preferences can come from risk attitudes, views of how work should be done and current goals. The paper argues that the parties need some shared understanding to cooperate, as well as complementary capabilities or information to make delegation valuable. System operation rights are granted by design, contract or rule and cannot be directly equated with human legal rights and responsibilities.

### 4.2 Delegation occurs through appraisal, distribution and coordination

![Figure 3. Concrete illustration of delegation constructs and mechanisms](assets/2021-MISQ-IS-delegation/figure-03.png)

**Figure 3. Concrete illustration of the IS delegation constructs and mechanisms**

Figure 3 enlarges the central part of Figure 2 and translates the three mechanisms into observable behaviors. In the appraisal row, the human-to-system direction gives confidence and compatibility as examples, while the system-to-human direction gives the human's capacity to intervene. The distribution row illustrates the transfer of decision rights and intervention responsibilities respectively. The coordination row uses the human's monitoring and the system's progress updates to show how the parties stay aligned. These directions are examples: the same mechanism can be initiated by either party in different tasks.

**Table 4. Problems addressed by the three delegation mechanisms**

| Mechanism | Problem addressed | Specific content |
|---|---|---|
| Appraisal | Can the other party take on the task, and is the transfer worthwhile? | Assess whether capabilities and goals fit, considering confidence, risk, cost and capacity to intervene; new information or outcomes can trigger reappraisal |
| Distribution | Which rights and responsibilities are transferred, and which are retained? | Transfer, negotiation and regulation define decision latitude, boundaries and conditions for exception handling |
| Coordination | After the transfer, how are interdependent actions managed? | Status updates, monitoring, intervention and handover; coordination relies on clear responsibility, predictable action and shared understanding |

In the example of delegating product screening to a system, the consumer first judges whether the system understands sizing and can identify expired offers: this is appraisal. Allowing the system to exclude products over budget autonomously while retaining payment confirmation is distribution. When a key attribute is missing, the system explains why and asks for input, and the consumer supplies it so the system can continue: this is coordination. If the missing information requires the consumer to perform a verification subtask originally handled by the system, the analysis should specify whether that subtask constitutes a delegation from the system back to the human.

## 5. Modeling guidelines and the paper's cases

### 5.1 Start from the task and choose the mechanism that answers the research question

The authors propose five guidelines. The first three are common starting points; the last two depend on the research objective. The logic runs from defining the task, to selecting mechanisms and actor attributes. Starting directly from general variables such as "trust" or "usefulness" risks skipping the rights that are actually handed over.

**Table 5. Five guidelines from framework to concrete research model**

| Guideline | What to determine | Design question |
|---|---|---|
| 1. Define the task or goal | Identify the most critical action requirements, complexity and outcomes | Does the study examine assignment, execution or final decision? Should the whole task or a subtask be examined? |
| 2. Select the delegation mechanism | Determine whether appraisal, distribution or coordination is most relevant | Does the question concern willingness to delegate, how much authority is transferred, or how handover works? |
| 3. Identify actor attributes | Select relevant endowments, preferences and roles for the task and mechanism | Which party holds the necessary data, knowledge or time? Who can refuse, monitor and take over? |
| 4. Include contextual attributes (where relevant) | Identify incentives and environmental complexity with explanatory power | At which step do task risk, organizational rules or information observability matter? |
| 5. Specify outcome feedback (where relevant) | Examine how outcomes reshape later appraisal and rights allocation | After success, delay or failure, how do confidence, rules and behavior change? |

### 5.2 The surgical assistance case: Why study delegation willingness first?

![Figure 4. A model of willingness to delegate to a surgical assistance system](assets/2021-MISQ-IS-delegation/figure-04.png)

**Figure 4. A model of willingness to delegate to an agentic surgical assistance system**

This case focuses on **whether a surgeon is willing to delegate part of the intraoperative decisions to the system**. The modeling emphasis is on optimizing the order of surgical operations and providing guidance that reduces error, both of which involve cognitive judgment and its digital presentation. In Figure 4, the surgeon's professional competence and responsibility are on the left, and the system's knowledge, monitoring capability and goals on the right. The benefits, risks, responsibilities and coordination effort listed in the middle show that what the surgeon appraises goes well beyond ease of system use. The surgeon must judge whether the system's recommendations can reach acceptable quality, when intervention is necessary, and whether handing over certain operational decisions is worthwhile.

The lower half of the figure places appraisal back into the surgical context. Tasks are dynamic and interdependent, and patient health is an important outcome. Actual progress and observable errors can feed into later judgments. The authors note that a variance model can explain initial willingness to delegate, while a process model can study how repeated interaction changes the scope of authorization and the intensity of monitoring. The former focuses on differences between conditions, the latter on sequence and evolution.

### 5.3 The open-source code review case: When the system delegates to a human, what counts as effective?

![Figure 5. A model of effective delegation in open-source software code review](assets/2021-MISQ-IS-delegation/figure-05.png)

**Figure 5. A model of effective delegation in open-source software code review**

This case treats a **bot that assigns code reviews as the delegator and a developer as the proxy**. Set in the workflow of open-source software projects, it distinguishes subtasks such as identifying the submitter, deciding whether a review is needed, identifying candidate reviewers, assigning the task and waiting for the result. The bot can assess who is suitable based on developers' knowledge domains, past performance and availability. Assignment determines who takes on the review, while notification, tracking and reporting of results express coordination.

At the bottom of Figure 5, effective delegation is operationalized as whether the review is completed, whether it is timely and how good its quality is. Even if the bot always finds a willing reviewer quickly, its decision model may still fail the quality goal if review quality is low. Conversely, optimizing only for quality may mean longer waits. The figure also feeds outcomes back to both parties: the bot can adjust its candidate selection rules, and developers can decide whether to accept future tasks based on how well past tasks matched them. This shows that delegation from system to human also requires explaining both parties' capabilities and preferences, rather than examining only how often developers use the system.

The two cases answer different questions. Surgical assistance starts with a human transferring decisions to a system, focusing on willingness and appraisal. Code review starts with a system assigning tasks to a human, emphasizing distribution, ongoing coordination and actual outcomes. This is precisely the point of the guidelines: start from the task and the outcome.

## 6. Advanced analysis and research applications

### 6.1 Bidirectional delegation is best identified within a concrete task chain

The direction of delegation depends on the level of analysis. In livestream shopping, if the unit of analysis is a single screening task, the consumer gives a budget and delegates candidate generation to the AI — a human-to-system direction. If the unit is the full purchase decision, the system may first take on screening and then ask the consumer to confirm a size condition that affects the choice. In that case, one can record how rights and responsibilities change across subtasks. Whether a reverse delegation has occurred depends on whether the system, acting within its own mandate, assigns the verification subtask to the consumer and whether the consumer assumes the corresponding rights and responsibilities. A system asking for input it cannot obtain may simply be coordinating to complete the original delegated task.

Use, acceptance of advice, willingness to delegate and actual delegation answer different questions. Opening an assistant is use; believing it is competent is part of appraisal; being willing to let it screen products is delegation willingness; actually letting it screen independently shows a change in task division. Empirical studies can observe these phenomena separately, avoiding the mistake of treating a user's overall attitude toward a tool as evidence of a transfer of a specific right.

### 6.2 How do task complexity and contextual complexity differ?

Task complexity concerns the difficulty of the task itself, such as weighing size, price, shipping and return conditions simultaneously, or one judgment depending on another. Contextual complexity concerns whether the environment in which the task occurs is stable, observable and controllable. For example, whether the same product changes price frequently during the study, whether offer-stacking rules can be checked, and whether the system can confirm the latest inventory. A subtask that computes prices can be simple, while frequent changes to prices and offers raise contextual complexity. Distinguishing the two helps determine whether what needs improving is the system's execution capability or its status monitoring and exception handover.

### 6.3 How can the framework inform research on livestream shopping assistants?

The following is an extension of the framework. For a livestream shopping assistant, the focus could be narrowed to "who is responsible for checking product fit" rather than broadly asking whether consumers use AI. First, define what product and after-sales information the assistant can access, and distinguish the user's own needs, the platform's goals and the ranking rules actually used by the system. Second, record whether the assistant can screen independently within set limits, when it must request human confirmation, and whether the consumer can revoke or modify the delegation. Finally, observe screening quality, errors and processing time together. Repeated observations of the same user can also show how experience changes the scope of later authorization.

This connects to Wang et al. (2025) in the same project: the field experiment estimates behavioral effects after opening a livestream assistant. Baird and Maruping's framework makes it possible to ask a finer complementary question: during consultation, which parts of discovery, verification, comparison and final decision does the consumer hand to the assistant? Together, the two studies can help separate the overall effect of a feature from the task division that produces it.

### 6.4 Extending the dyad to designers, platforms and outcome bearers

The paper's research roadmap proposes three extensions. Including designers prompts questions about who determines the system's decision goals, for whom it optimizes, and how users change their delegation after learning those goals. Including platforms and other systems makes it possible to study how dependencies and risks propagate when tasks are transferred among multiple agents. Including outcome bearers makes it possible to examine people who did not take part in the delegation decision but are affected by it. In the surgical case, for example, the patient has a direct stake in the outcome; in code review, results also affect the submitter and later maintainers of the code.

In livestream commerce, the consumer and the assistant are only one dyad. The platform may set service goals, the streamer or merchant supplies product data, and the consumer bears the consequences of purchase. The dyadic framework is well suited to explaining how a subtask is divided at first. If the object of study is the coordination between platform goals and consumer interests, third parties and their rights and responsibilities can be brought into the analysis.

## References

Baird, A., & Maruping, L. M. (2021). The next generation of research on IS use: A theoretical framework of delegation to and from agentic IS artifacts. *MIS Quarterly, 45*(1), 315–341. [https://doi.org/10.25300/MISQ/2021/15882](https://doi.org/10.25300/MISQ/2021/15882)

Wang, L., Huang, N., He, Y., Liu, D., Guo, X., Sun, Y., & Cheng, G. (2025). Artificial intelligence (AI) assistant in online shopping: A randomized field experiment on a livestream selling platform. *Information Systems Research, 36*(4), 2358–2374. [https://doi.org/10.1287/isre.2023.0103](https://doi.org/10.1287/isre.2023.0103)
