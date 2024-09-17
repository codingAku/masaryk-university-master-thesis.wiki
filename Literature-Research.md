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