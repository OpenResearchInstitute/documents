# 7 Bias and Network Resiliency

## The Question

How are neural networks models being applied to traffic pattern prediction and network resiliency, and how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?

## Interpretation

The question is compound sentence. It's a union of two independent clauses. The first is "How are neural networks models being applied to traffic pattern prediction and network resiliency" and the second is "how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?"

There is value in carefully considering these questions independently.

In this chapter, 'neural network models' is read as machine learning models generally, and not exclusively neural network models. There are telecommunications automations that do not learn but have the same bias as models that do learn. Some examples are discussed below.   

## Relevance and High-Level Context

### Is Bias a Compelling Issue in AI? Why Should We Care?

Yes, because bias is a compelling issue in all human activity, including computing. The following examples are evidence for taking bias in AI/ML telecommunications networks seriously. The examples in this section outline the scope of the effects directly relevant to public communications networks. 

#### Education and Academia

https://aiandeducation.mit.edu/report/

"AI presents substantial practical concerns for our community, from data privacy and confidentiality to questions around disparate access, bias, fairness, and accountability. AI’s explosive growth and ascendance also raise important questions for society, from the environmental impact of AI data centers, to the use of intellectual property and training data, to the overall human impact of the technology and the industry."

"AI is only a tool, and students are responsible for all work they submit, including any inaccurate, biased, offensive, or unethical content produced with the assistance of generative AI."

"Ethical use requires each of us and all of us together to explore issues our community has not yet worked through, including judgments about the provenance of training data; the potential for bias; the risk of homogenization in outputs; environmental and resource cost; intellectual property issues; and the line between assistance and misrepresentation of authorship."

"Finally, when allowing or encouraging AI use, instructors should make sure students understand that LLMs can fabricate facts and citations, code generation tools can produce incorrect or insecure code, and image generation tools can produce biased, offensive, or otherwise inappropriate outputs."

#### Theological 

102. The use of AI is never a purely technical matter: when it enters processes that affect people’s lives, it touches on rights, opportunities, status and freedom. Important and sensitive decisions — concerning employment, credit, access to public services or even a person’s reputation — risk being fully delegated to automated systems that do not know “compassion, mercy, forgiveness, and above all, the hope that people are able to change,” [125] and can therefore give rise to new forms of exclusion. There are clearly harmful uses, such as the manipulation of information or violations of privacy. Yet there is also a subtler danger, for when AI systems present themselves as neutral and objective, they end up reflecting and reinforcing the stereotypes or ideological bias of their designers and developers.

132. The use of digital platforms and AI systems is driving profound changes in public and political communication. Tools that could foster dialogue and participation are often used to construct distorted narratives and blur the boundaries between truth and falsehood, mixing facts with opinions. Disinformation did not begin with AI, yet today it finds a powerful amplifier in AI. The ability to manipulate content, images and videos exposes people to biased or misleading perspectives. This problem has both cultural and moral dimensions, since the quality of public communication depends directly on social trust and, in turn, shapes it. At the same time, truthful information does not arise from centralized or automated control. In public discourse, the truth of facts has a rational dimension, as it requires verification, cross-checking of sources and responsible argumentation. Moreover, it is deeply relational, built through bonds of trust and shared practices, as well as an honest exchange with others and with the world. Only the shared pursuit of the veracity of facts, perceived as a common good, can provide a solid foundation for just communication.

#### Journalistic

Sinnreich, A., & Gilbert, J. (2024). The secret life of data: Navigating hype and uncertainty in the age of algorithmic surveillance. The MIT Press.

"Virtually every form of AI and algorithm you've ever interacted with, knowingly or not, displays similar tendencies to reproduce the racism, sexism, homophobia, and other forms of bias that plague human societies worldwide" (page 69). 

#### Conclusions

Humans are inherently biased.

Computers are frequently assumed to be objective calculating machines, incapable of stereotype or prejudice. This has never been true in the past, and is less true now and in the future, with AI/ML. 

Algorithms and AI do not simply reproduce bias, but can amplify stereotypes and prejudice in feedback loops that produce decisions at a pace that is far faster than a human supervisor can correct. The sheer speed at which decisions can be made in traffic pattern prediction and network traffic management is motivation enough for weighing and considering federal regulations. 

## Taxonomy of Bias

Algorithmic Bias comes from the design of the model. Algorithmic bias is the idea that software always reflects the world around it in a way that is neither neutral nor objective, and thus amplifies the distortions, errors, and biases of the people who create and use it. The use of algorithms in our daily life disproportionately affects those who face the greatest disadvantages, especially if they are underrepresented in the training data that was used to create the algorithm. Algorithmic bias comes from how the model is designed, framed, and optimized. For example, a model can be biased due to selection of objective functions that embed assumptions about who is to benefit from traffic over a telecommunications network. A model can have algorithmic bias even when the data is clean. 

Training Bias comes from the selection of and quality of the data used to train the model. A neural network is designed to learn from training data sets. Skewed, incomplete, or unrepresentative data fed into a model creates training bias. The model itself might be well-designed, exhibiting little to no algorithmic bias, and still suffer from training bias. 

Confirmation Bias comes from an individual or group repeatedly selecting the algorithmic results that fit specific pre-existing sets of beliefs or goals, and feeding those results back into that or another model. Confirmation bias can appear post-deployment in neural networks. There is a relationship between the objective functions legitimately and authentically chosen to train a model, which is considered to be a positive thing, and confirmation bias, which is considered to be a negative thing. 

Statistical Bias is systematic model errors from overly simple assumptions about the data, the sampling rate, the data type used to represent the values, or a lack of resolution or accuracy in the labeling. A model with little algorithmic and/or little training bias can have statistical bias. Statistical bias alone can cause an otherwise good model to fail. 

## First Clause

`How are neural networks models being applied to traffic pattern prediction and network resiliency`



The 3GPP study of machine learning in the radio network was approved in September 2020. The follow-on specification work is listed under Release 18. The work package for Release 18 was endorsed in 2021 and was frozen in June 2024. This release introduced AI and Machine Learning frameworks for the air interface and NG-RAN, and also studied machine learning on the radio link itself. Field trials addressed relatively narrow use cases such as energy-saving thresholds and application classification. The 2024 survey says earlier convolutional and recurrent models "precision is insufficient to serve a network scheduling application." Vendors did ship their own automation before Release 18. Much of these automations are rules-based, and not AI/ML. Automated and learned are distinct categories. 


## Second Clause

`How might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?`

### Routing Paper Compared to Stanford Streaming Experiment

Two papers illustrate an answer to this question.

Let's consider a Tale of Two Models to illustrate an answer to this question. We have a Routing Paper, "Quality, Reliability, Security and Robustness in Heterogeneous Systems" (Qshine 2018, Ho Chi Minh City, December 3 to 4, 2018), Springer, 2019. DOI 10.1007/978-3-030-14413-5_2. This is a model trained and tested entirely in simulation, or "Math Land". Then, we have the Stanford Streaming Experiment, "Learning in situ: a randomized experiment in video streaming," 17th USENIX Symposium on Networked Systems Design and Implementation (NSDI 20), February 2020, pp. 495–511. This experiment uses real network data. 

Inside a simulator you only have the world you built. If that world has smooth synthetic traffic, your model may never meet a burst. It would be like playing a video game where all your opponents score average damage, never ambush you, and don't work together. The routing paper never leaves that world. Its traffic is generated from formulas, and its new model is compared only with an earlier learned model, not with the ordinary routing that networks use today. It shows that one design beats another in Math Land. It cannot show what either would do for customers.

The Stanford experiment shows what happens when a model does meet customers. Schemes that had done well in simulators and emulators struggled to beat a simple rule on the real Internet. The authors also ran a direct test of the training environment: they took their own winning design, trained it in emulation instead of on live data, and deployed it. They describe its real-world performance as "horrible," though the paper gives no numbers for it. The design was the same. Only the training world changed. That is training bias in its plainest form.

The experiment also shows who is harmed. It is the people on slow connections. Connections under 6 megabits per second were 14% of viewing time but 83% of stalls. Only 4% of streams stalled at all. An average over everyone hides the group where nearly all the failures happen.

Finally, it shows how hard harm is to detect. Roughly two stream-years of data are needed to tell apart schemes that differ by 15%. A short trial cannot show that a system does no harm.

ORI's reading: the routing paper illustrates statistical bias, because its synthetic traffic rests on simplified assumptions. The Stanford experiment illustrates training bias, because the training world differs from the deployment world, and a measurement problem, because averages and small samples hide the damage.


| | Routing paper (R15.9), "MathLand" | Stanford streaming experiment (R13.7) | 
| --- | --- | --- |
| Core Task | Choosing routes in a network | Choosing video quality over a network |
| Where it was Tested | a simulator, one 24-node topology | The live Internet, 38.6 years of video to 63,508 users | 
| Traffic | Generated from formulas, exponential packet gaps | Whatever real viewers' connections did |
| Compared Against | One other learned agent | Five schemes, including a simple rule-based one and a simulation-trained learned one |
| Assignment | not applicable | Randomized and blinded per session |
| Reported Uncertainty | Mean of 10 runs | Confidence intervals, based on data |
| Result | New design beats old design, inside the simulator | Scheme rankings came out qualitatively different from emulation |


One or two papers is not the entire field, but the routing paper is an example of a common practice. The use of synthetic or emulated data to train wireless and wireline networking models is common because of the difficulty of collecting enough diverse labelled data to successfully train a model at all. One or two papers can't represent the field or all network operators, but the survey article "A Survey on Deep Learning for Cellular Traffic Prediction," Intelligent Computing, vol. 3, Article 0054, published January 5, 2024. DOI 10.34133/icomputing.0054 explains that this field lacks cellular traffic prediction benchmarks entirely. This makes developing reliable network models and discerning recommendations more difficult than if standardized benchmarks existed.

These two papers are different tasks, and one or two papers are not a field. We offer the routing paper as an example of a known pattern, not as a criticism of its authors. There are practical reasons the pattern exists. A model that learns by trial and error needs somewhere to make bad decisions, and no operator offers a live network for that (ORI's reading; source needed). For fault detection, real failures are rare and the data that exists is mostly private [R14.2]. And for cellular traffic prediction specifically, a 2024 survey reports that the field has no common benchmark and that only six publications share their code [R13.1]. Without benchmarks, two claims about model performance cannot be compared, which makes it harder to develop reliable models and harder for this working group to recommend one approach over another.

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

1. Adapt your product or service for an AI-aware world.
2. Center people and the consumer experience. A human-centered approach with AI as an augmentative tool. The people are the point of the communications service. 
3. Build processes, teams and tools to enable continuous grounded reflection, iteration and improvement. Ad-hoc "human in the loop" added-at-the-last-minute processes and procedues are not "good enough".


