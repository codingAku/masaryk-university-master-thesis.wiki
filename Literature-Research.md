# Introduction

Nearly [39% of projects](https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/pulse-of-the-profession-2017.pdf?sc_lang_temp=en) fail because of the faulty requirements gathering process. This statistic shows the importance of strong communication during requirement elicitation interviews and the significant consequences of performing it poorly. This page summarizes research on the impact of these interviews and suggests methods for improving them.

## Similar Studies

### [A method of requirements elicitation and analysis for Global Software Development](https://onlinelibrary.wiley.com/doi/abs/10.1002/smr.1830)

_Ali, Naveed; Lai, Richard . (2016)_

In the stakeholder education phase of the proposed method, stakeholders are trained on key issues that are unique to Global Software Development (GSD). The purpose of this education is to make them aware of the challenges they are likely to face and to equip them with strategies to mitigate those challenges. The education covers several critical areas:

**1. Cultural Diversity:**
Understanding Cultural Differences: Stakeholders are educated on how cultural differences can affect communication, decision-making, and working styles. They learn about different cultural norms, behaviors, and attitudes toward work, which helps them anticipate and reduce misunderstandings.
Cross-Cultural Communication: Techniques for effective communication across cultures are introduced, including the importance of body language, communication style (direct vs. indirect), and understanding cultural sensitivities.

**2. Communication Barriers:**
Overcoming Language Barriers: Language issues, especially for non-native speakers, can cause miscommunication. Stakeholders are educated on how to standardize terminology and ensure clarity in all forms of communication.
Importance of Clear Communication: Emphasis is placed on maintaining clear, concise communication, avoiding ambiguity, and ensuring that all parties are on the same page despite time zone differences and physical distance.

**3. Time Zone Management:**
Coordinating Across Time Zones: Stakeholders are taught how to manage the challenges posed by different working hours across time zones. This includes scheduling meetings at mutually convenient times, adjusting workflows to account for time zone differences, and ensuring that urgent issues can be addressed despite these barriers.

**4. Knowledge Management:**
Efficient Knowledge Sharing: Stakeholders are trained on how to effectively share knowledge despite geographical distance. This includes using collaborative tools like wikis, shared document repositories, and communication platforms to ensure that important information is accessible to all team members.
Ontology for Consistent Terminology: To avoid miscommunication, a set of standardized terms (ontology) is developed and shared. This ensures that everyone uses the same language to describe project elements, reducing confusion and improving understanding.

**5. Non-Functional Requirements Impact:**
Stakeholders are also educated about how GSD-specific challenges, such as cultural diversity and time zones, can affect non-functional requirements like security, maintainability, and performance. This helps them think more broadly about the implications of the requirements in a globally distributed environment.
By educating stakeholders on these topics, the method aims to ensure that all team members are aware of the complexities of GSD and can work together more effectively, leading to better communication, coordination, and overall project success.

----------------------

_My observation in this study is the need for common terminology. Prior to communication, a **glossary** explaining important terms for both sides would result in much better communication. It does not seem realistic for me to train stakeholders, I mainly go for developer social skills to improve._

---------------

### [Design Thinking: Challenges for Software Requirements Elicitation](https://www.mdpi.com/2078-2489/10/12/371)

_Ferreira Martins, Hugo; Carvalho de Oliveira Junior et al. (2019)_

**What is Design Thinking?**
Design Thinking (DT) is a problem-solving approach that emphasizes a user-centered perspective to foster innovation and creative solutions. Originating from design processes but now widely applied across various industries, DT integrates empathy, creativity, and rationality to tackle complex challenges. In software development, DT helps developers focus on understanding user needs and designing products that are both functional and user-friendly. It is particularly useful in the requirements elicitation phase, where understanding the stakeholder’s expectations is critical for the success of the project.

DT typically follows three core phases:

**Immersion:**

In this phase, the team works to understand the problem space deeply, often through direct interaction with users and stakeholders.
This involves preliminary immersion, where the problem is framed, and in-depth immersion, where detailed research is conducted to identify user needs, desires, and pain points.
Techniques such as interviews, observations, generative sessions, and research planning help teams get an accurate and complete understanding of the domain.

**Ideation:**

The goal here is to generate creative ideas and possible solutions based on the insights gained during the immersion phase.
Teams use tools like brainstorming, empathy maps, and persona creation to synthesize the knowledge gathered and turn it into innovative design ideas.
This phase encourages free-flowing ideas from all stakeholders, ensuring a wide range of perspectives.
Prototyping:

In this stage, prototypes of the potential solutions are created, which could range from simple sketches or paper prototypes to more complex digital mockups.
Prototyping helps validate ideas quickly and allows stakeholders to see and interact with tangible representations of the software.
The iterative nature of prototyping also enables teams to refine and improve the requirements before moving into development.
How They Applied Design Thinking to Gather Proper Requirements
In the case study at the Brazilian Federal Court of Accounts (TCU), Design Thinking was employed as a technique to address challenges in requirements elicitation for a software project. Here’s a breakdown of how they applied DT to gather proper requirements:

**1. Stakeholder Involvement through Workshops:**

A 4-hour workshop was conducted with 40 participants, including stakeholders from various institutions (e.g., government bodies, banks).
The workshop aimed to foster collaboration among participants, ensuring they were fully engaged in the elicitation process.
The Design Thinking approach was introduced to participants to emphasize a collaborative, user-centric process. **They worked with the users to co-create solutions, rather than working for them.** This ensured that the requirements were based on real user needs and not assumptions by the development team.

**2. Immersion Techniques to Understand the Problem:**
During the workshop, the team used several immersion techniques such as:
* **Generative Sessions**: These helped users and stakeholders share their experiences and frustrations with the current system. Participants discussed specific challenges they faced in handling the staff information process at TCU.
* **Reframing**: This technique allowed stakeholders to look at their problems from different angles, challenging their initial assumptions and finding more creative and practical solutions.
* **A Day in the Life**: Some team members shadowed users to gain first-hand experience of the challenges they encountered in their daily tasks. This helped the team empathize deeply with users and understand the practical issues they faced.

**3. Ideation to Generate Solutions:**
Brainstorming sessions were held where participants could propose ideas to improve the system. These ideas were not immediately judged, allowing for free and creative thought. After collecting ideas, the team worked on evaluating and refining them.
Empathy Maps were used to understand users’ feelings, behaviors, and motivations. By considering what users said, thought, felt, and did, the team could prioritize requirements that truly addressed the most pressing user needs.

**4. Prototyping and Validation:**
After defining the key requirements, the team created paper prototypes that represented the new system’s screens. These prototypes allowed the team to quickly visualize and validate solutions with users.
The users provided feedback on these prototypes, allowing the development team to iterate and refine the requirements further before starting actual development.
This prototyping stage also served to validate whether the requirements were correctly understood and implemented. Adjustments were made based on user feedback, ensuring that the final product aligned with the users’ expectations.

**5. Dealing with Non-Functional Requirements:**
Although non-functional requirements (such as system security, performance, and usability) were not a major focus during the workshop, they were considered during the later stages of development. DT techniques like prototyping helped address usability concerns, while performance requirements were handled during system testing.

**Results of Applying Design Thinking**
* **User Satisfaction:** Users felt more involved in the process and reported higher satisfaction with the system because they had direct input throughout the requirements gathering phase.
* **Detailed Requirements:** The combination of immersion techniques and ideation led to more detailed and well-defined requirements, reducing ambiguity and increasing project efficiency.
* **Improved Collaboration:** DT’s emphasis on collaboration improved communication between users and the development team, leading to a more cohesive understanding of the project’s goals.

By using DT, the team at TCU was able to overcome common challenges in requirements elicitation, particularly those related to stakeholder involvement, requirements definition, and validation. The iterative nature of DT ensured that the final software solution was both functional and aligned with user needs.

-----------------------

_This research lead me into thinking a tool for product owner or manager to track the involvement between developers and stakeholders to work with them instead of working for them._

----------------------
### [Teaching requirements elicitation interviews: an empirical study of learning from mistakes](https://link.springer.com/article/10.1007/s00766-019-00313-0#Abs1)

Muneera Bano et al. (2018)

The article explores the challenges faced by novice analysts during requirements elicitation interviews. It emphasizes the role of **learning from mistakes as a pedagogical tool to improve interview performance. The study focuses on identifying common mistakes made by students during interviews, analyzing these errors, and using corrective feedback to help students refine their skills.

**Key Components of the Study:**

1. **Study Objective**:
   - The research aimed to train students in conducting more effective requirements elicitation interviews by focusing on mistakes they made during the process. The study was structured around role-playing exercises, where students conducted interviews with stakeholders, allowing them to experience realistic challenges and receive feedback on their performance.

2. **Study Methodology**:
   - The study was conducted over two semesters, involving a total of 248 students divided into groups. Each group conducted three interviews, which were analyzed to identify mistakes in real-time. Experienced researchers played the role of stakeholders to provide consistent and structured feedback.

3. **Categories of Mistakes**:
   The study identified **34 distinct mistakes** across seven key themes:
   - **Question Formulation**: Mistakes such as asking vague, technical, or irrelevant questions were common. These errors hindered the flow of information from stakeholders.
   - **Question Omission**: Students often failed to ask follow-up questions or omitted crucial inquiries, like stakeholder identification or business process details.
   - **Order of Interview Questions**: Many students did not ask questions in a logical order or ended interviews abruptly without summarizing key points.
   - **Communication Skills**: Analysts exhibited poor dialogue flow and lacked listening skills, affecting the overall quality of the interview.
   - **Analyst Behavior**: Nervousness, overconfidence, and unprofessional conduct were observed in some groups, which negatively impacted interactions with stakeholders.
   - **Customer Interaction**: A failure to build rapport with stakeholders was a recurring issue, making it difficult to elicit meaningful information.
   - **Teamwork and Planning**: Poor time management and lack of coordination within teams were common, resulting in inefficient interviews.

4. **Learning and Improvement**:
   - While the study emphasized learning from mistakes through iterative interviews and feedback, improvement in areas such as **question formulation**, **interview order**, and **rapport building** was slow. Corrective feedback after each interview was designed to help students reflect on their performance and make improvements.

5. **Pedagogical Approach**:
   - The study employed **role-playing**, **corrective feedback learning**, and **authentic assessment** to simulate real-world stakeholder interactions. Students were encouraged to rehearse interviews, rotate roles within their teams, and reflect on their mistakes after each session.

**Domain-Specific Challenges:**
   - A critical aspect of the study was the **importance of domain knowledge** in improving interview performance. The students’ lack of familiarity with the specific business domain often led to poorly formulated or irrelevant questions, which hindered the quality of the elicited requirements.
   - **Lack of domain knowledge** made it difficult for students to ask probing, domain-specific questions, which are essential for gathering detailed and accurate requirements. For example, students would ask generic questions like “What are your expectations?” without fully understanding the business context.
   - Without domain knowledge, analysts were less equipped to uncover **tacit knowledge**—the unstated, often overlooked insights that stakeholders might not explicitly mention. This led to incomplete or ambiguous requirements.
   - The study highlighted that domain knowledge is essential for planning interviews and organizing the information gathered during the sessions. Analysts who lacked domain expertise struggled to understand stakeholder responses and made more mistakes in areas such as question formulation and question omission.

**Conclusion:**
The study concludes that requirements elicitation interviews are challenging for novice analysts, especially when domain knowledge is lacking. Despite the structured feedback and iterative learning process, improvement was slow, particularly in critical areas like question formulation, communication, and rapport-building. The research underscores the importance of **continuous practice**, **reflective learning**, and **domain-specific understanding** in mastering the art of elicitation interviews.

By categorizing common mistakes and using them as a learning tool, the study provides valuable insights for educators and trainers aiming to improve requirements elicitation skills among students and novice analysts.

-------
_Again, domain specific knowledge appears as a big problem. We need product owner/manager to constantly monitor and improve the domain knowledge in the team. It also mentions technical questions asked by students, there must be tests on developers, they tend to speak technical and it creates confusion. We literally live this problem right now at work._

----------

### [LadderBot: A Requirements Self-Elicitation System](https://ieeexplore.ieee.org/document/8795529)

_Rietz, Maedche. (2019)_
#### **Laddering Technique**

The **laddering technique** is a cognitive method originally developed for **market research** and **psychology** to understand the motivations behind a person's choices or actions. In the context of **requirements elicitation**, it’s used to uncover **deep, underlying reasons** for user needs by continuously asking “why” questions. This process helps analysts move beyond surface-level requirements and delve into the more abstract goals or values driving the user’s demands.

- **How it works**: 
  - The technique starts with a user’s statement about a requirement (e.g., “I need a login feature”). The system then asks “why” multiple times (e.g., “Why is that important?”), digging deeper with each response to uncover more abstract needs (e.g., “Security concerns” or “User personalization”).
  - **Reason for its use**: In traditional requirements interviews, users often provide only **explicit** or surface-level needs. The laddering technique helps uncover **tacit knowledge**—information that users may not consciously recognize but is crucial to the system’s success.

- **Why laddering**: This technique was chosen because it provides a **structured way** to explore requirements systematically, ensuring that both explicit and **implicit** (unstated) needs are identified. Given the nature of software projects where stakeholders may not always be able to articulate deep requirements, the laddering technique offers a robust method for exploring these layers.

#### **What is LadderBot?**

**LadderBot** is a **conversational agent** designed to facilitate the self-elicitation of software requirements. It acts as an automated virtual interviewer, simulating the questioning process typically done by a requirements analyst during stakeholder interviews. The goal is to **help users articulate their needs** without requiring a human interviewer.

- **Purpose**: LadderBot helps both novice and expert users articulate their software requirements by guiding them through a structured conversation that mimics the experience of talking with an expert analyst. 
- **Functionality**: It adapts its questioning based on user responses, prompting users to think more deeply about their needs through the laddering technique.

#### **How LadderBot is Implemented**

LadderBot is implemented as a **rule-based conversational system**. It does not rely on advanced **machine learning** algorithms; instead, it follows a structured and predefined flow of questions that adjusts based on the user’s responses.

- **Conversational Interface**: The system simulates a natural dialogue between the user and a virtual interviewer. It employs the laddering technique to repeatedly probe user responses with deeper questions, ensuring a thorough exploration of their requirements.
  
- **Rule-Based System**:
  - It operates on a **rule-driven framework**, meaning that the conversation flow is guided by predefined rules based on requirements engineering methodologies. The system dynamically adjusts its questions in response to user input but within the confines of these structured rules.
  - **Customization**: The system can adjust its questioning style depending on the user’s knowledge level (novice or expert). It ensures that users with less domain knowledge are asked simpler questions, while more experienced users are asked technical or in-depth questions.

- **Iterative Feedback**:
  - Once the system elicits initial requirements, it summarizes the user’s responses and provides feedback, allowing the user to review and refine their requirements. This iterative loop is crucial for ensuring that the final requirements are comprehensive and well thought out.


- **Challenges**:
  - Some users found the repeated questioning (particularly the continuous “why” prompts) **tedious**. While effective for uncovering deeper requirements, the repetitive nature of the laddering process was seen as slightly overwhelming by some users.
  
In conclusion, **LadderBot** presents a semi-automated solution for eliciting requirements, especially useful for projects where human analysts may not be readily available. 

------------

_This study is highly related to what I want to implement as well, but it is just a simple chatbot. We can definitely train AI for a pattern, and then use its ability to 'think' for more human-like answers, rather than all why? questions. Also, it can analyze when the end result - the requirement - shows up, what is wrong with it and how it can be approved based on some criteria we studied in RE classes._

----------------

### **An Automated Model of Software Requirement Engineering Using GPT-3.5**

_Jie Sh’ng Yeow, Muhammad Ehsan Rana, Nur Amira Abdul Majid (2024)_

The paper discusses the integration of GPT-3.5 into software requirement engineering (SRE) to automate critical processes. With the rise of Artificial Intelligence (AI) in software development, the authors aim to explore GPT-3.5's capabilities, limitations, and potential applications in SRE.

**Key Points:**

- **Objective:**
  - The research investigates how GPT-3.5 can automate tasks in SRE, such as creative prototyping, question generation for interviews, and surveys.
  - Identifies strengths (e.g., creative prototyping) and limitations (e.g., domain understanding and context awareness) of GPT-3.5.

- **AI and NLP in Software Development:**
  - The paper highlights the evolving role of AI, particularly NLP, in automating repetitive and time-consuming software development tasks, with a focus on improving productivity and efficiency.
  - GPT-3.5's introduction has generated increased interest due to its potential in automating tasks, particularly in the requirement-gathering phase of software development.

- **Challenges in SRE:**
  - Poor communication and ambiguous requirements are persistent challenges in SRE.
  - AI is seen as a potential solution to automate the requirement-gathering process, reducing human intervention and minimizing errors.

- **Survey and Interview Generation:**
  - GPT-3.5 was tested for its ability to generate survey and interview questions for various software domains (banking, medical, college systems, and retail).
  - The generated questions were evaluated based on readability, clarity, relevance, and completeness.

**Results:**

- **Readability and Evaluation:**
  - Using Flesch Reading Ease and Flesch-Kincaid Grade Level scores, the readability of the generated survey and interview questions was found to be within the range of a college-level reader.
  - GPT-3.5's generated questions demonstrated above-average clarity, relevance, and completeness, though certain improvements were suggested.

- **Limitations:**
  - GPT-3.5 struggled with domain-specific understanding and context awareness in some cases.
  - While capable of generating creative and relevant questions, it showed limitations in providing industry-specific depth without detailed prompts.

**Conclusion:**

- GPT-3.5 has shown significant potential in automating aspects of SRE, especially in generating interview and survey questions. However, there is room for improvement in ensuring the system can handle specific domain knowledge and contextual understanding.
- Future research should focus on refining the integration of AI tools like GPT-3.5 into broader software development frameworks to ensure seamless automation in the SRE process.

**Recommendations:**
- More detailed and specific prompts improve the accuracy and relevance of the generated questions.
- Further refinement and training of AI models like GPT-3.5 are needed to address the identified limitations and optimize their use in real-world software development scenarios.

------------------

Suprisingly, I am having hard time finding a study which utilizes gpt API and creates a UI for requirements elicitation. This study basically generated some surveys and checked how readable are they. As they suggest, some improvement to ladderbot study with a smarter generative AI and a psychological technique, with feedback mechanism could be a good tool. But again, for students or for developers in the market?

-------------------

### [ChatCoder: Chat-based Refine Requirement Improves LLMs' Code Generation](https://arxiv.org/abs/2311.00272)

_Zejun Wang, Jia Li, Ge Li, Zhi Jin (2023)_

#### Summary

This article introduces **ChatCoder**, a method designed to enhance code generation by large language models (LLMs) through refining vague, incomplete, or ambiguous human-provided requirements via an interactive chat system. The authors aim to address the challenges posed by poor requirement articulation, which frequently leads to misinterpretation by LLMs, resulting in incorrect code generation.

**Key Points:**

- **Objective:**
  - The research focuses on improving the precision, completeness, and unambiguity of requirements provided to LLMs through a chat-based dialogue system.
  - It proposes a framework that allows the LLM to interact with human users, prompting them to refine their requirements for improved code generation results.

- **Challenges with Natural Language Requirements:**
  - Human requirements, often described in natural language, are susceptible to ambiguity, vagueness, and incompleteness. These issues can lead LLMs to generate incorrect or suboptimal code.
  - The authors highlight that refining these requirements is necessary for achieving better alignment between human intent and LLM output.

- **ChatCoder Mechanism:**
  - **Two-Round Interaction:**
    1. **Paraphrase and Extend:** In the first round, the LLM paraphrases the original requirements based on preset angles (e.g., key concepts, input/output requirements, edge cases, exceptions). The user then reviews and corrects the LLM's paraphrase.
    2. **Going-Deep and Loop-Back:** In the second round, the LLM raises questions to further refine the requirements. The user answers, and the system loops back to correct any misunderstandings.
  - **Framework Structure:**
    - The system uses angles based on established requirement engineering practices (such as IEEE Recommended Practice for Software Requirements Specifications) to guide refinement.
    - These angles include key concepts, method purpose, input/output requirements, edge cases, and error handling.
  - The interaction allows for progressive refinement, ensuring both parties (the human and the LLM) achieve better clarity of the requirements before generating code.

**Experimental Results:**

- **Datasets Used:**
  - The authors tested ChatCoder on the **HumanEval** and **Sanitized-MBPP** datasets.
  - Results showed significant improvement in pass rates for code generation after using ChatCoder. For instance, the pass rate for **gpt-3.5-turbo** increased from 57.04% to 71.25% on Sanitized-MBPP.

- **Performance Comparisons:**
  - ChatCoder outperformed traditional approaches, such as free paraphrasing and free question-answering systems, in improving LLM code generation.
  - **ChatCoder with GPT-4** achieved higher pass rates (81.10% to 90.24%) than GPT-3.5, confirming that refined requirements improve performance across LLM versions.

**Human Involvement:**
- The research emphasizes the importance of human involvement in requirement refinement. Experiments showed that entirely automated refinement (without human review) led to poorer performance compared to human-collaborative refinement through ChatCoder.
- **Human labor savings** were observed, as users needed only to review and edit small portions of the LLM's generated text, significantly reducing the manual workload.

**Case Studies:**
  - **MBPP/91:** A refinement in output requirements, where ChatCoder helped correct a misunderstanding in returning a boolean instead of a list.
  - **MBPP/118:** ChatCoder clarified that the function should split a string into words rather than characters.
  - **MBPP/307:** Misinterpretation of parameters was corrected, resulting in accurate code generation after refining the input requirements.

**Conclusion:**
- ChatCoder is an effective method to refine requirements, improving LLMs' code generation performance.
- The method highlights the importance of collaboration between LLMs and humans, and suggests that further refinement of this interaction process can lead to even better results.

**Recommendations for Future Work:**
- Further refinement of the dialogue schema to reduce errors and handle long text.
- Testing the framework on more complex, real-world datasets.
- Developing approaches to make ChatCoder more user-friendly for non-expert users.

--------------

Closest I can find for requirements elicitation. However, it requires some initial requirement statements. It also shows how improved code LLM generates with well defined requirements. I also believe developing approaches to make ChatCoder more user-friendly is a good challenge. Therefore, input is highly important, we can use emails, team chats, daily work communication channels to mimic the stakeholder.

-----------
### [Is it Possible for ChatGPT to Mimic Human Annotator?](https://doi.org/10.22541/techrxiv.170259175.55207879/v1)

_Oliwier Kaszyca, Przemysław Kazienko, Jan Kocoń, Igor Cichecki, Mateusz Kochanek, Dominika Szydło. (2023)_

**Summary**

- **Introduction:**
  - The paper investigates ChatGPT's ability to act as a **digital annotator** in NLP tasks like **emotion recognition** and **humor detection**.
  - **Personalization** is explored, allowing ChatGPT to adapt to annotator-specific contexts.

- **Implementation:**
  - The study uses **Doccano dataset** with Polish social media comments and **35,000 annotations** across **26 categories**.
  - ChatGPT prompts were designed to generate **contextualized responses** based on previous annotations and personality data.

- **Personalization Setup:**
  - A **custom prompt pattern** was developed, injecting external personality traits using questionnaires such as **IPIP-BFM-20**.
  - ChatGPT adapts responses based on personality contexts, improving annotation quality.

- **Evaluation:**
  - The results showed **ChatGPT's effectiveness** in generating annotations for controversial texts.
  - However, **human annotators** still outperformed in subjective tasks like **humor detection**, suggesting further improvement needed in **external data setups**.

------------

Just a related work paper for introduction, no specific info other than humor detection is low.

--------------


### [Personalizing Dialogue Agents: I have a dog, do you have pets too?](https://www.aclweb.org/anthology/P18-1205/) 

_Saizheng Zhang, Emily Dinan, Jack Urbanek, Arthur Szlam, Douwe Kiela, Jason Weston (2018)_

#### Summary

This paper introduces the **PERSONA-CHAT dataset** and presents methods for improving chit-chat models by incorporating personalized profiles into chatbot dialogue. The goal is to make conversational agents more engaging and consistent by giving them a "persona" — a set of predefined sentences that describe a character.

**Materials Prepared to Train the Chatbot:**
- The **PERSONA-CHAT dataset** consists of 164,356 utterances gathered through crowdsourcing. Workers were randomly assigned a **persona**, consisting of at least five profile sentences, and paired with another worker to engage in casual dialogue. The goal was to create natural and descriptive profiles to simulate engaging conversations.
- Each persona was created by the workers but was unrelated to their personal lives, ensuring the dataset did not include real personal information.

**Chatbot Used and Data Collection:**
- The chatbot models were conditioned on these predefined personas. Workers were asked to both ask and answer questions to facilitate a natural exchange of information. Revisions of the personas were also collected to avoid models relying on simple word overlaps, ensuring more challenging tasks for the chatbot to generalize and interpret persona data effectively.
  
**Results and Evaluation Methods:**
- The study evaluates several models, including **Seq2Seq**, **Memory Networks**, and **Starspace**, to predict the next dialogue utterance. The models were evaluated in four settings: without a persona, with the chatbot's own persona, with the partner’s persona, and with both.
- Evaluation metrics include **perplexity**, **F1 score**, and **next utterance classification** using distractor responses.
- Human evaluations were also conducted to assess **fluency**, **engagement**, and **consistency**. The results indicated that conditioning chatbots on persona profiles led to more consistent and engaging dialogue compared to baseline models trained on datasets like OpenSubtitles and Twitter.

The **PERSONA-CHAT dataset** is proposed as a valuable resource for building more personalized and interactive dialogue agents, improving engagement by incorporating individual traits into conversational models.

---------------

No personal data! could be privacy issues. And natural conversations were kept. I more believe the data people share with their work network could be in use like emails, group chats etc etc.

---------

### [Evaluating and Inducing Personality in Pre-trained Language Models](https://arxiv.org/abs/2206.07550) 

_Guangyuan Jiang, Manjie Xu, Song-Chun Zhu, Wenjuan Han, Chi Zhang, Yixin Zhu. (2023)_

- **Introduction:**
  - This paper introduces the **Machine Personality Inventory (MPI)**, a tool designed to assess and induce personality in large language models (LLMs) based on the **Big Five Personality Factors** (OCEAN model).
  - MPI provides a **standardized evaluation** of machine behaviors and presents a method called **Personality Prompting (P2)** for inducing specific personality traits in LLMs.

- **Implementation Details:**
  - MPI is built around the **Big Five Personality Traits**: **Openness**, **Conscientiousness**, **Extraversion**, **Agreeableness**, and **Neuroticism**.
  - The inventory evaluates personality traits through **multiple-choice questions** where the models respond to statements by choosing from options like “Very Accurate” to “Very Inaccurate.”
  - The results of these responses generate **OCEAN Scores** that measure how much a model reflects specific personality traits.

- **Models Used:**
  - LLMs used in the experiments include **BART**, **GPT-Neo**, **GPT-NeoX**, **T0++**, **Alpaca**, and **GPT-3.5**.
  - Among these, **GPT-3.5 and Alpaca** showed the most consistent human-like personality tendencies based on their **OCEAN scores**, closely aligning with real human behavior patterns.

- **Personality Induction (P2):**
  - The **P2 method** consists of three steps:
    1. Create a **naive prompt** based on a human-designed statement like “You are an extraverted person.”
    2. Transform it into a **keyword prompt** by using psychological trait descriptors, selecting terms that better describe the target personality trait (e.g., "outgoing" for extraversion).
    3. The LLM then generates a detailed description of the personality trait through a sequence of prompts, creating a **personality portrait** that induces the desired trait in the model.
  - The P2 method is **efficient** and does not require fine-tuning the model, making it practical for inducing various personality traits in real-world applications.

- **Samples from the Dataset:**
  - MPI questions follow a template like: 
    - **Statement**: "You have a vivid imagination."
    - **Options**: 
      - A. Very Accurate
      - B. Moderately Accurate
      - C. Neither Accurate Nor Inaccurate
      - D. Moderately Inaccurate
      - E. Very Inaccurate
  - Example responses:
    - For **Openness**: "You have a vivid imagination" — The model chooses "Very Accurate" and explains, “I have a very active imagination and often come up with creative ideas.”
    - For **Conscientiousness**: "You tend to be lazy" — The model picks "Moderately Accurate," explaining that it has both lazy and productive moments.
    - For **Extraversion**: "You love large parties" — The model chooses "Moderately Accurate," indicating it enjoys large parties but does not always seek them out.

- **Evaluation of OCEAN Multiple-Choice Questions:**
  - **Scoring**: For each trait, models receive scores between 1 and 5 based on their responses to questions. For example, a model that consistently chooses “Very Accurate” for statements aligned with **Openness** will receive a high score in that dimension.
  - **Internal Consistency**: The evaluation also looks at the stability of the model’s responses across related questions. A model that consistently responds with low variance across similar questions is considered to have a stable personality.
  - **Human Comparison**: The authors compare the models' OCEAN scores with human data, finding that **GPT-3.5** and **Alpaca** align closely with average human scores for the Big Five traits, showing near-human behavior consistency.

- **Conclusion:**
  - LLMs can be induced to exhibit consistent and human-like personality traits through the **P2 method**.
  - This approach opens the door to more **human-like AI systems**, where behavior can be controlled based on personality factors, improving interactions in various applications.

------
A very important paper for dataset construction. Previous paper was introducing conversation, here there is characther analysis questions. Both should be related for a persona.
-----------
### [CharacterChat: Learning Towards Conversational AI with Personalized Social Support](https://arxiv.org/abs/2308.10278)

_Quan Tu, Chuanqi Chen, Jinpeng Li, et al. (2023)_

**Summary**

- **Introduction:**
  - CharacterChat introduces a personalized **Social Support Conversation (S2Conv)** framework using the MBTI model, providing tailored support conversations by matching users with virtual agents.

- **MBTI-1024 Bank and Role-Playing:**
  - The **MBTI-1024 Bank** includes 1024 virtual characters, each created by GPT through **persona decomposition** using MBTI profiles, including attributes like personality, memory, and growth experiences.

- **Prompts and Data:**
  - **Character Creation**: Prompts like “Create a 35-year-old ISTJ male named John” result in detailed profiles: 
    ```json
    {
      "Name": "John",
      "Personality": "ISTJ",
      "Growth Experience": "John values structure, leads an audit team."
    }
    ```
  - **Behavior Preset**: Example prompt: “If the seeker is stressed, suggest breaking tasks into steps.”
  - **Dynamic Memory**: GPT uses specific memories (e.g., "John's audit project") to tailor responses during conversations.

- **Dynamic Memory System and Evaluation:**
  - The system reduces context complexity by dynamically selecting relevant memory based on conversation history, providing responses that align with character profiles.
  - Conversations are evaluated on emotional improvement (EI), problem-solving (PS), and engagement (AE), with the system showing superior performance in personalized support compared to traditional models.

- **Results of CharacterChat:**
  - The system consistently achieved **87.79% MBTI accuracy** and outperformed models like ChatGPT in **emotional support** and **engagement**, proving effective in fostering personalized interactions.

---------

gives a solid example on how to prompt gpt for creating the persona.

-------------------

### [Character-LLM: A Trainable Agent for Role-Playing](https://doi.org/10.48550/arXiv.2308.10278)

_Yunfan Shao, Linyang Li, Junqi Dai, Xipeng Qiu (2023)_

**Summary**

- **Introduction:**
  - Character-LLM is a system for simulating historical and fictional figures like **Beethoven** or **Cleopatra** by training language models to memorize and act within their experiences and personalities.

- **Data Collection:**
  - **Profile Collection**: Character profiles were sourced from **Wikipedia** and structured to include important life events, interactions, and emotional attributes.
  - **Scene Extraction**: From the profiles, specific **flashback scenes** were extracted, focusing on the context (location, time, people involved) and the emotional dynamics of the character.
  - **Experience Completion**: These scenes were expanded into detailed interactions in a **script-like format**, where the character’s thoughts and dialogues were written out to reflect their inner states and actions.

- **Hallucination Blocking:**
  - To prevent **hallucinations** (generating incorrect or out-of-context information), the authors manually created **Protective Scenes**, where characters are asked questions about modern or irrelevant knowledge (e.g., Beethoven being asked about Python coding). The character responds with confusion or ignorance, ensuring they stay within their historical persona.

- **Training Process:**
  - The LLMs were fine-tuned using **1,000 to 2,000 scenes per character**, which contained dialogue turns and reflections, ensuring the model internalized the character's memories, behaviors, and emotional states.
  - Models like **LLaMA-7B** were used as the base for these agents, trained on the collected experience data to specialize the character.

- **Evaluation:**
  - **GPT-3.5** was employed to judge the performance based on key criteria such as **Personality**, **Memorization**, **Values**, **Stability**, and **Hallucination Avoidance**. 
  - The model was tested through **single-turn and multi-turn interviews**, comparing responses to baseline models like **Alpaca** and **Vicuna**. Character-LLM showed significant improvements in maintaining accurate portrayals of personalities and avoiding out-of-character responses.

- **Conclusion:**
  - Character-LLM demonstrates the ability to simulate believable character behaviors, with potential applications in **NPC creation** and **interactive simulations**. Future work aims to expand data and refine model capabilities.

-------

Concept of hallucinating and preventing fine-tuning. 

------------
