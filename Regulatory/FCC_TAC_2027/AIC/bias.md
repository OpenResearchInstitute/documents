# 7 Bias and Network Resiliency

## The Question

`How are neural networks models being applied to traffic pattern prediction and network resiliency, and how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?`

## Interpretation

The question, a compound sentence, is a union of two independent clauses. The first clause is "How are neural networks models being applied to traffic pattern prediction and network resiliency". The second clause is "how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?"

There is value in carefully considering these questions independently.

In this chapter, 'neural network models' is read as machine learning models generally, and not exclusively neural networks. There are telecommunications automations that do not learn but have the same bias as models that do learn. 

## Relevance and High-Level Context

### Is Bias a Compelling Issue in AI? Why Should We Care?

Yes, because bias is a compelling issue in all human activity, including computing. The following examples are evidence for taking bias in AI/ML telecommunications networks seriously. The examples in this section outline the scope of the effects directly relevant to public telecommunications networks. 

#### Education and Academic Context

https://aiandeducation.mit.edu/report/

"AI presents substantial practical concerns for our community, from data privacy and confidentiality to questions around disparate access, bias, fairness, and accountability. AI’s explosive growth and ascendance also raise important questions for society, from the environmental impact of AI data centers, to the use of intellectual property and training data, to the overall human impact of the technology and the industry."

"AI is only a tool, and students are responsible for all work they submit, including any inaccurate, biased, offensive, or unethical content produced with the assistance of generative AI."

"Ethical use requires each of us and all of us together to explore issues our community has not yet worked through, including judgments about the provenance of training data; the potential for bias; the risk of homogenization in outputs; environmental and resource cost; intellectual property issues; and the line between assistance and misrepresentation of authorship."

"Finally, when allowing or encouraging AI use, instructors should make sure students understand that LLMs can fabricate facts and citations, code generation tools can produce incorrect or insecure code, and image generation tools can produce biased, offensive, or otherwise inappropriate outputs."

#### Theological Context

Leo XIV. (2026). "Magnifica humanitas: On safeguarding the human person in the time of artificial intelligence" Encyclical letter. Vatican. 

102. The use of AI is never a purely technical matter: when it enters processes that affect people’s lives, it touches on rights, opportunities, status and freedom. Important and sensitive decisions — concerning employment, credit, access to public services or even a person’s reputation — risk being fully delegated to automated systems that do not know “compassion, mercy, forgiveness, and above all, the hope that people are able to change,” [125] and can therefore give rise to new forms of exclusion. There are clearly harmful uses, such as the manipulation of information or violations of privacy. Yet there is also a subtler danger, for when AI systems present themselves as neutral and objective, they end up reflecting and reinforcing the stereotypes or ideological bias of their designers and developers.

132. The use of digital platforms and AI systems is driving profound changes in public and political communication. Tools that could foster dialogue and participation are often used to construct distorted narratives and blur the boundaries between truth and falsehood, mixing facts with opinions. Disinformation did not begin with AI, yet today it finds a powerful amplifier in AI. The ability to manipulate content, images and videos exposes people to biased or misleading perspectives. This problem has both cultural and moral dimensions, since the quality of public communication depends directly on social trust and, in turn, shapes it. At the same time, truthful information does not arise from centralized or automated control. In public discourse, the truth of facts has a rational dimension, as it requires verification, cross-checking of sources and responsible argumentation. Moreover, it is deeply relational, built through bonds of trust and shared practices, as well as an honest exchange with others and with the world. Only the shared pursuit of the veracity of facts, perceived as a common good, can provide a solid foundation for just communication.

#### Journalistic Context

Sinnreich, A., & Gilbert, J. (2024). The secret life of data: Navigating hype and uncertainty in the age of algorithmic surveillance. The MIT Press.

"Virtually every form of AI and algorithm you've ever interacted with, knowingly or not, displays similar tendencies to reproduce the racism, sexism, homophobia, and other forms of bias that plague human societies worldwide" (page 69). 

#### Conclusions

Humans are inherently biased.

Computers are frequently assumed to be objective calculating machines, incapable of stereotype or prejudice. This has never been true in the past, and is less true now and in the future, with AI/ML. 

Algorithms and AI do not simply reproduce bias, but can amplify stereotypes and prejudice in feedback loops that produce decisions at a pace that is far faster than a human supervisor can correct. The sheer speed at which decisions can be made in traffic pattern prediction and network traffic management is motivation enough for weighing and considering federal regulations. 

## Taxonomy of Bias

Algorithmic Bias comes from the design of the model. Algorithmic bias is the idea that software always reflects the world around it in a way that is neither neutral nor objective, and thus amplifies the distortions, errors, and biases of the people who create and use it. The use of algorithms in our daily life disproportionately affects those who face the greatest disadvantages, especially if they are underrepresented in the training data that was used to create the algorithm. Algorithmic bias comes from how the model is designed, framed, and optimized. For example, a model can be biased due to selection of objective functions that embed assumptions about who is to benefit from traffic over a telecommunications network. A model can have algorithmic bias even when the data is clean.

Example: A scheduler told to maximize total throughput can starve phones with weak signal (R15.4). 

Training Bias comes from the selection of and quality of the data used to train the model. A neural network is designed to learn from training data sets. Skewed, incomplete, or unrepresentative data fed into a model creates training bias. The model itself might be well-designed, exhibiting little to no algorithmic bias, and still suffer from training bias. 

Example: Using Wi-Fi traces to estimate loss for wired clients overestimates the loss (R15.15). 

Confirmation Bias comes from an individual or group repeatedly selecting the algorithmic results that fit specific pre-existing sets of beliefs or goals, and feeding those results back into that or another model. Confirmation bias can appear post-deployment in neural networks. There is a relationship between the objective functions legitimately and authentically chosen to train a model, which is considered to be a positive thing, and confirmation bias, which is considered to be a negative thing. 

Example: Sending many clients to a server that looked good degrades it for later clients (R15.15). 

Statistical Bias is systematic model errors from overly simple assumptions about the data, the sampling rate, the data type used to represent the values, or a lack of resolution or accuracy in the labeling. A model with little algorithmic and/or little training bias can have statistical bias. Statistical bias alone can cause an otherwise good model to fail. 

Example: Assuming measured throughput doesn't depend on what was sent gives "misleading performance estimates." (R15.15)

## First Clause

`How are neural networks models being applied to traffic pattern prediction and network resiliency`

For traffic prediction and resiliency, machine learning is doing three jobs. First, forecasting traffic. Second, steering traffic and equipment using those forecasts. And, third, watching for faults. Machine learning is also used in signal processing, on the radio link itself. That is outside this question, but we draw on it in the second clause, because it is where the standards body has tested what happens when a model leaves the environment it was trained in.

In networks carrying real customers today, the role of machine learning is narrow. A model predicts or classifies, and a conventional, rule-based mechanism acts on the result. The published operator trials cover two uses, saving energy and recognizing applications. The cellular standards added support for three uses in 2024. Everything more ambitious that we found, including models that route or schedule traffic directly, has been tested in simulation or on recorded data, not on a network in service.

That gap between what is studied and what is running is the main finding of this section. It matters for the second clause, because the risks of a model depend on where it was tested and on what.

### How we read the question

"Neural network models." We read this as machine learning models generally. At least one deployed example in our sources is not a neural network (R13.4), and operators use whichever kind of model works. "Regular" automation that does not use machine learning can produced biased results as well.

"Network resiliency." We tie this to the Commission's own definitions, including the outage definition in its reporting rules (R1.1) and its strategic objective on resiliency and rapid restoration (R5.3). Resiliency has two directions here. Models can be used for resiliency, by predicting and locating faults. Models can also become something resiliency depends on. This section covers the first. The second belongs with the second clause and with ORI's supply-chain paper.

"Being applied." We sort evidence into four levels. Has the application been written into a standard? Tried by an operator on a live network? Tested on data recorded from a real network? Or tested only in simulation?

### What is actually in use?

| Job | What Does it Do? | Evidence | Evidence Level |
| --- | --- | --- | --- |
| Forecast | Predicts traffic per cell or area or time period | Research literature, tested mostly on two public data sets from 2013 (R13.1) | Recorded data |
| Steer to Save Energy | Predicts quiet periods so equipment can power down | Operator trials in China and in the UK (R13.4), (R13.5), cellular standards (R13.2) | Standards and live trials |
| Steer to Load Balance and Manage Handovers | Predicts load and movement | Cellular standards (R13.2), no published trial result found so far | Standards |
| Steer to prioritize by application | Recognizes the application and assigns priority handling | One operator trial (R13.4) | Live trial |
| Steer the route or schedule directly | The model itself makes the decisions | Tested on recorded traffic (R13.6) or in simulation (R15.9). Other unverified live tests mentioned but not published | Recorded data and simulation |
| Predict and Diagnose Faults | Detect and alert on degrading equipment and suggest root causes | Research, limited by scarce failure data (R14.2), operator trial of root cause diagnosis (R13.4) | Mostly research |

Some cold water: Researchers at a large operator write that the precision of earlier deep learning forecasting models "is insufficient to serve a network scheduling application" (R13.1). And when a university team tested learned control schemes on 63,508 real users, schemes that had done well in simulation struggled to beat a simple rule (R13.7).

### What do the cellular standards say?

The 3rd Generation Partnership Project (3GPP) approved a study of machine learning in the radio access network in September 2020 (R13.2). Release 18, completed in 2024, turned that study into specifications supporting three uses: saving energy, balancing load between cells, and managing handovers. The same release studied machine learning on the radio link itself. For two of the techniques studied there, the group reached no consensus to recommend specification work (R15.10).

ORI's reading: "automated" and "learned" are different claims. Much network automation follows fixed rules, and a statement that a network is run by AI should say which is meant. We do not yet have a source for how much operator automation is rule-based and how much is using machine learning. 

### Beyond cellular

Cellular is where the majority of published machine learning trials are, but it is only one of several networks the Commission oversees. A first-pass best-effort survey ordered by reach suggests that the networks reaching the most households show the least machine learning. Cable broadband and Wi-Fi coordination run mostly on analytics and database rules. The Citizens Broadband Radio Service, often discussed in this council, is small by comparison. It has several hundred thousand radios against several hundred million mobile connections, though most of its radios are rural. 

One automated decision already touches nearly every phone line, and this is the blocking of unwanted calls by "reasonable analytics." The Commission has written rules about the errors, including a process for callers who are wrongly blocked. ORI's reading is that this is a working precedent for regulating what an automated system does without first deciding what kind of model is inside it. 

### What we are looking for and have not yet found

A verified real-world test of a model that makes routing or scheduling decisions itself in a carrier network.

Any published comparison of model performance between rural and urban areas, or between new and old equipment.

A count of people served by the Citizens Broadband Radio Service.

Evidence about machine learning in satellite broadband operations.

### Conclusions

1. Where a model was tested decides what it can be trusted with. The standards body's own evaluation of radio-link models used simulated channels, with a dense urban baseline and no rural scenario. Models trained in one environment and used in another sometimes lost substantial accuracy, and models trained on a mix that included the target environment did not (R15.10).
2. What a model is told to maximize decides who is served. This is true of rule-based schedulers as well as learned ones. (R15.4) (R15.8)
3. A model the network depends on is a new way for the network to fail. This connects to ORI's supply-chain paper.

## Second Clause

`How might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?`

### Routing Paper Compared to Stanford Streaming Experiment

Let's consider a Tale of Two Models to illustrate an answer to this question. We have a Routing Paper, "Quality, Reliability, Security and Robustness in Heterogeneous Systems" (Qshine 2018, Ho Chi Minh City, December 3 to 4, 2018), Springer, 2019. DOI 10.1007/978-3-030-14413-5_2. This is a model trained and tested entirely in simulation, or "Math Land". Then, we have the Stanford Streaming Experiment, "Learning in situ: a randomized experiment in video streaming," 17th USENIX Symposium on Networked Systems Design and Implementation (NSDI 20), February 2020, pp. 495–511. This experiment uses real network data. 

Inside a simulator you only have the world you built. If that world has smooth synthetic traffic, your model may never meet a burst. It would be like playing a video game where all your opponents score average damage, never ambush you, and don't work together. The routing paper never leaves that world. Its traffic is generated from formulas, and its new model is compared only with an earlier learned model, not with the ordinary routing that networks use today. It shows that one design beats another in Math Land. It cannot show what either would do for customers.

The Stanford experiment shows what happens when a model does meet customers. Schemes that had done well in simulators and emulators struggled to beat a simple rule on the real Internet. The authors also ran a direct test of the training environment: they took their own winning design, trained it in emulation instead of on live data, and deployed it. They describe its real-world performance as "horrible," though the paper gives no numbers for it. The design was the same. Only the training world changed. That points to training bias, though the authors found it was not the only cause.

The experiment also shows where the outcome is decided. It is on slow connections. Connections under 6 megabits per second were 14% of viewing time but 83% of stalls. Only 4% of streams stalled at all. An average over everyone hides the group where nearly all the failures happen.

Finally, it shows how hard harm is to detect. Roughly two stream-years of data are needed to tell apart schemes that differ by 15%. A short trial cannot show that a system does no harm.

ORI's reading: the routing paper illustrates statistical bias, because its synthetic traffic rests on simplified assumptions. The Stanford experiment illustrates training bias, because the training world differs from the deployment world, and a measurement problem, because averages and small samples hide the damage.

One or two papers is not the entire field, and these two papers tackle different tasks. The routing paper is an example of a common practice. The use of synthetic or emulated data to train wireless and wireline networking models is common because of the difficulty of collecting enough diverse labelled data to successfully train a model at all. A model that learns by trial and error needs somewhere to make bad decisions, and no operator offers a live network for that. Operators "may be reluctant to carry out real-traffic experiments to avoid disruption" and violations of service agreements (R15.15). For fault detection, real failures are rare and the data that exists is mostly private (R14.2). 

### Facebook

Another large test came out differently. Facebook compared a learned policy against its existing hand-built algorithm across more than 30 million video sessions for a week. The learned policy delivered 1.6% higher video quality with slightly fewer stalls, and sessions on its slowest connections improved the most (R15.13). In ORI's reading, three things stand out. It was trained on recordings from the same service it would run on, not on synthetic traffic. Engineers chose what it should optimize, searching for settings that raised quality without letting stalls get worse. And, what they deployed was not the neural network. They translated it into a simple formula that engineers could read and verify, and accepted a small loss in performance to do so.

| | Routing paper (R15.9), "MathLand" | Stanford streaming experiment (R13.7) | Facebook video experiment (R15.13) |
| --- | --- | --- | --- |
| Core Task | Choosing routes in a network | Choosing video quality over a network | Choosing video quality over a network |
| Where it was Tested | A simulator, one 24-node topology | The live Internet, 38.6 years of video to 63,508 users | Facebook's production web video service, one week, more than 30 million sessions worldwide |
| Traffic | Generated from formulas, exponential packet gaps | Whatever real viewers' connections did | Whatever real viewers' connections did, mostly well-connected desktops and laptops |
| Trained On | The same simulator it was tested in | The winning scheme on data from its own live service; others in simulation or emulation | A simulator replaying more than 100,000 recordings from the production service |
| Compared Against | One other learned agent | Five schemes, including a simple rule-based one and a simulation-trained learned one | One: the company's existing hand-built algorithm |
| Assignment | Not applicable | Randomized and blinded per session | An A/B test; the paper does not say how sessions were assigned |
| Reported Uncertainty | Mean of 10 runs | Confidence intervals, based on data | 95% and 99% confidence intervals, day by day |
| Result | New design beats old design, inside the simulator | Scheme rankings came out qualitatively different from emulation | Learned policy modestly ahead: 1.6% higher quality, 0.4% fewer stalls, with the largest gains on slow connections. What ran for users was a simple formula fitted to the learned policy, not the neural network |

For cellular traffic prediction specifically, a 2024 survey reports that the field has no common benchmark and that only six publications share their code (R13.1). Without benchmarks, two claims about model performance cannot be compared, which makes it harder to develop reliable models and harder for this working group to recommend one approach over another. We offer the routing paper as an example of a known pattern, not as a criticism of its authors. There are practical reasons the patterns exist.

### What the cellular standards body found when it tested its own models

Release 18 of the cellular standards included a study of machine learning on the radio link itself, covering how a phone reports channel conditions, how beams are selected, and positioning (R15.10). The study is useful here because it tested, on purpose, what happens when a model is trained in one radio environment and used in another.

Radio channels in a dense city and across open farmland are physically different. A model that compresses or predicts channel conditions learns from channel data, so a model trained on one kind of place may be biased when used in another. This is where that concern has its technical roots.

The study's results, which come from simulations submitted by participating companies (R15.10). 

1. Trained in one outdoor setting, tested in another. Results were split. Fourteen sources saw the model carry over. Thirteen saw moderate or significant degradation, between 1.69% and 31.6% depending on the pair of settings.
2. Trained indoors, tested outdoors. "Significant performance degradations are observed," between 5.55% and 27.7%.
3. Trained on a mix that included the target setting. The model carried over, with 0% to 4% loss.
4. Trained at one user speed, tested at another. Losses up to 76.85%.

The study group reached no consensus to recommend channel compression or prediction for specification work. 

No rural setting was evaluated. The words "rural" and "suburban" do not appear in the report. The baseline is dense urban. The others are urban and indoor.

Everything was simulated. The study's method is statistical channel models. Whether field data are needed to assess "robustness in real-world environments" is listed as a matter to discuss, and the Release 19 version of the report is still asking how the group would collect field data and agree on it.

The safety net is untested. The proposed protection is to monitor a model and fall back to non-AI operation when it underperforms. For channel prediction, the report states that "performance monitoring accuracy has not been evaluated." What does "underperformance" mean? 

ORI's reading: the models work where they were trained and can fail where they weren't. Rural America was not in the training set or the test set. This is Math Land again, at the level of the standards themselves.

One participant's overview of the study describes verifying generalization as "an intricate task" and warns that overfitting to standardized test setups may compromise robustness in "real-world environments" (R15.11).



## Recommendations 

### Version 1: 

1. Adapt your product or service for an AI-aware world.
2. Center people and the consumer experience. A human-centered approach with AI as an augmentative tool. The people are the point of the communications service. 
3. Build processes, teams and tools to enable continuous grounded reflection, iteration and improvement. Ad-hoc "human in the loop" added-at-the-last-minute processes and procedues are not "good enough".

### Version 2:

These are provisional. They follow from the evidence in this chapter and from the practices NIST recommends for managing bias in automated systems (R15.8). NIST wrote for all sectors and drew its examples from hiring, lending, and health care. We carefully apply the same practices (NIST:) to networks (In networks:). 

NIST's central advice is that bias cannot be removed once and declared gone. It has to be actively managed over the life of a system, by people who are responsible for it (R15.8). The recommendations below ask the same of machine learning in networks.

1. Ask where it was tested. When a claim about a model's performance in a network comes before the Commission, the claim should state whether the result comes from simulation, from recorded data, or from a live network, and which conditions were included.

NIST: document and communicate the limits of where a model's outputs apply, and take special care when a model trained on one dataset is used on another (R15.8, page 18).
In networks: the cellular standards body's study of radio-link models used simulated channels and no rural scenario (R15.10). A routing model can look good without ever leaving a simulator (R15.9).

2. Ask for results by group, not only on average. Performance should be reported separately for the users most likely to be poorly served, such as those on slow connections or in rural areas.

NIST: a deployed system may perform differently for different groups, and monitoring should be able to show it (R15.8, pages 42 to 43).
In networks: in one large experiment, slow connections were 14% of viewing time and 83% of stalls (R13.7). A second experiment reported slow and fast connections separately, which shows it can be done (R15.13). 

3. Expect monitoring after deployment, not a single test before it. A model that passed its tests should still be watched in service and retested as conditions change.

NIST: deploy monitoring that alerts people when problems appear, and update and recalibrate models on current, representative data (R15.8, pages 27 and 42).
In networks: the standards body's own study reported that the accuracy of performance monitoring for one class of radio-link models had not been evaluated (R15.10). Model drift is a fact. The world changes around the model, therefore accurate performance monitoring for compliance is necessary. In the one field trial of learned load balancing we found, the authors watched dropped connections and service availability while the policy ran, and used those measures to judge that a 57% rise in handovers was acceptable (R15.19).

4. Keep a way to contest an automated decision. People and businesses affected by an automated network decision need a way to report an error and have it corrected.

NIST: feedback channels let users flag wrong or harmful results and seek recourse (R15.8, page 43).
In networks: the Commission already does this for call blocking, where callers who are wrongly blocked have a process for redress. CHECK: the call-blocking sources (R17) are really good search results only and we don't have a paper for this in hand yet. Essentially, there needs to be a way to appeal an automated decision. 

5. Ask what the system was told to optimize, and who decided. An operator using an automated system to manage traffic should be able to state its objective in plain terms.

NIST: the choice of what a model optimizes can itself carry bias (R15.8, pages 22 to 23). Publishing a system's code is not enough, because the code may show only an innocent-looking goal. What matters is the effect of that goal in context (R15.8, page 29).
In networks: a scheduler told to maximize total throughput can starve phones with weak signal (R15.4). In the one deployment we found where engineers describe this choice, they set the trade-off between quality and stalls themselves and deployed a version they could read and verify (R15.13).

6. Do not rely only on the builder's own evaluation. Encourage independent tests, shared benchmarks, and published data, so that claims can be compared.

NIST: important design decisions should be open to challenge by people with the standing to change them, and assessments should not be left only to the team that built the system (R15.8, page 46).
In networks: a published intrusion detector scored an average of 0.282 (on a scale where 1 is perfect) when independent researchers retested it on a campus network (R15.1). Cellular traffic prediction has no common benchmark, and only six publications share their code (R13.1).
The Commission has a direct interest here. Traces from its own Measuring Broadband America program were used to train one of the learned schemes in the Stanford experiment, and the researchers found those traces differed markedly from what real viewers experienced (R13.7).

7. Treat "a human in the loop" as something to design, not something to add. Human review that is bolted on at the end is not a safeguard.

NIST: human oversight has to account for the ways people themselves introduce or amplify bias, and NIST states that it is still developing guidance on how to do this well (R15.8, page 38).
This supports the chapter's earlier point that last-minute "human in the loop" procedures are not good enough.
