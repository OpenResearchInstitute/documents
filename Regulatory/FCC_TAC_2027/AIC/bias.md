# 7 Bias and Network Resiliency

## The Question

How are neural networks models being applied to traffic pattern prediction and network resiliency, and how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?

## Interpretation

The question is compound sentence. It's a union of two independent clauses. The first is "How are neural networks models being applied to traffic pattern prediction and network resiliency" and the second is "how might such models potentially bias decision-making as it may affect network traffic management and overall system reliability?"

There is value in carefully considering these questions independently.

In this chapter, 'neural network models' is read as machine learning models generally, and not exclusively neural network models. There are telecommunications automations that do not learn but have the same bias as models that do learn. Some examples are discussed below.   

## Relevance and High-Level Context

### Is Bias a Compelling Issue in AI? 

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




## How?


## Recommendations 

1. Adapt your product or service for an AI-aware world.
2. Center people and the consumer experience. A human-centered approach with AI as an augmentative tool. The people are the point of the communications service. 
3. Build processes, teams and tools to enable continuous grounded reflection, iteration and improvement. Ad-hoc "human in the loop" added-at-the-last-minute processes and procedues are not "good enough".


