# AI as a Creative Partner in Organizations

Building AI course project

## Summary

This project proposes an AI creative assistant that collaborates with employees to generate ideas, explore alternative perspectives, and develop creative solutions while keeping humans responsible for evaluation and final decisions.

Background

Creativity is an important part of organizational innovation. Employees are often expected to develop new ideas, solve problems, improve existing processes, and respond to changing customer and organizational needs. However, creative problem-solving can be difficult when employees face time pressure, repetitive work, limited information, or difficulty looking at a problem from different perspectives.

The development of generative artificial intelligence (AI) creates new possibilities for supporting employees during creative work. Instead of using AI only to automate repetitive tasks, organizations could use it as a collaborative partner that helps employees explore possibilities, challenge assumptions, and develop new approaches to problems.

Research suggests that AI can support employee creativity in certain contexts. Jia et al. (2024), for example, found in a field experiment that AI assistance could increase employees’ creativity in subsequent customer interactions. However, the effect was stronger among higher-skilled employees, showing that AI does not necessarily benefit everyone in the same way.

Research has also examined the use of generative AI specifically for creative tasks. Lee and Chung (2024) conducted five experiments and found that ChatGPT helped participants generate more creative ideas than participants who did not use technology or who used conventional web search. Their findings suggest that generative AI can help people combine concepts and develop creative ideas.

However, simply giving people access to AI does not guarantee better creativity. McGuire et al. (2024) found that people benefited more when they co-created with AI rather than simply editing AI-generated content. This suggests that employees should remain active participants in the creative process instead of becoming passive editors of AI output.

Similarly, Heyman et al. (2024) developed the Supermind Ideator, a system that combines a large language model with structured prompts and a specialized interface. Their experiment found that participants using the structured system generated more innovative ideas than people working alone or using ChatGPT without the additional creative structure.

These findings motivate my project.

The proposed system is an AI creative collaboration assistant that helps employees brainstorm, question assumptions, explore different perspectives, combine ideas, and develop promising concepts.

The main question of this project is:

How can organizations use AI to expand employee creativity without making employees dependent on AI-generated ideas?

The goal is not to create an AI that replaces creative employees. Instead, the goal is to design a human-centered system in which AI expands the creative space while employees remain responsible for judgment, interpretation, selection, and final decisions.

How is it used?

The proposed AI assistant would be used when an employee or team faces a problem that requires creative thinking.

For example:

* A product-development team needs ideas for improving a product.
* An HR team wants to improve employee engagement.
* A marketing team needs new campaign concepts.
* A production team wants to find a more efficient way to organize a process.

The interaction could follow several stages:

1. Define the problem

The employee describes the problem, goal, constraints, and relevant organizational context.

2. Explore the problem

Instead of immediately producing a solution, the AI asks questions and helps the employee look at the problem from different perspectives.

3. Generate alternatives

The AI produces multiple possible approaches, including conventional ideas, alternative perspectives, combinations of existing ideas, and more unusual possibilities.

4. Human reflection

The employee reviews the suggestions and identifies which ideas are useful, unrealistic, interesting, or irrelevant.

The employee can also develop new ideas inspired by the AI’s suggestions.

5. Develop the idea

The AI helps the employee expand and refine selected ideas by identifying potential weaknesses, suggesting alternatives, and asking questions that encourage deeper thinking.

6. Human evaluation and decision

The employee or team makes the final decision. The AI does not decide which idea should be implemented.

Proposed workflow

Employee identifies a problem
            ↓
AI explores the problem
            ↓
AI generates different perspectives
            ↓
Employee reflects and selects
            ↓
AI helps develop selected ideas
            ↓
Human evaluation
            ↓
Final decision

The system would primarily be used by employees and teams, but managers and innovation departments could also use it to support organizational problem-solving.

Different users may have different needs. Employees need a system that supports their expertise rather than replacing it. Managers may be interested in innovation and productivity, while organizations need to consider privacy, security, fairness, and responsible AI use.

The system should therefore present AI outputs as suggestions rather than answers. Employees should always be able to reject, modify, or ignore AI-generated ideas.

Data sources and AI methods

The proposed system would depend mainly on organizational and user-provided information rather than collecting large amounts of personal data.

Possible data sources include:

* Employee descriptions of problems and challenges
* Organizational documents, where appropriate
* Previous ideas or innovation projects, with permission
* Product or service information
* Customer feedback, where appropriate
* Employee feedback about AI-generated suggestions
* Human evaluations of the usefulness and originality of ideas

The system could use Natural Language Processing (NLP) to understand employees’ descriptions of problems and relevant organizational information.

A Large Language Model (LLM) could generate alternative perspectives, questions, examples, and possible solutions. Generative AI is particularly relevant because it can produce multiple possible ideas from a relatively short description of a problem.

The system could also use a recommendation mechanism to organize ideas according to criteria such as relevance, feasibility, novelty, or similarity to previous ideas.

Another important component would be human feedback. Employees could rate suggestions, explain why an idea was useful or not useful, and select ideas that they want to develop further.

The system would not simply ask an AI model:

“Give me ten creative ideas.”

Instead, it would provide a structured creative process. For example, it could ask:

* What assumptions are we making about this problem?
* How would another industry approach this problem?
* What would happen if we removed one of the main constraints?
* Can two existing ideas be combined?
* What is an unusual solution that we have not considered?
* What are the weaknesses of our current idea?
* How could we make this idea more useful to the people affected by it?

This structured approach is inspired by research showing that the design of human–AI collaboration can influence creative outcomes (McGuire et al., 2024; Heyman et al., 2024).

The quality of the system would not be measured only by the number of ideas it generates. Possible evaluation criteria would include:

* Originality
* Usefulness
* Diversity of ideas
* Feasibility
* Employee satisfaction
* Employee involvement in the creative process

Challenges

The proposed system has several important limitations and ethical challenges.

1. Overdependence on AI

If employees rely too heavily on AI, they may stop developing their own ideas before asking the system for suggestions. This could reduce independent thinking.

The system should therefore encourage employees to contribute their own ideas and reflections alongside AI suggestions.

2. Loss of human involvement

If employees only select or edit AI-generated ideas, they may become less actively involved in the creative process. McGuire et al. (2024) suggest that co-creation can be more beneficial than simply editing AI-generated content.

For this reason, the proposed system should encourage employees to interact with, question, and develop AI suggestions rather than simply accept them.

3. AI-generated errors

Generative AI can produce inaccurate, unrealistic, or misleading information. Employees should therefore verify important information and use human judgment when evaluating AI-generated suggestions.

4. Bias

AI systems learn patterns from data, and those patterns can contain biases. An AI creativity assistant could unintentionally favor certain perspectives, industries, cultures, or types of solutions.

The system should therefore encourage multiple perspectives rather than presenting one output as the objectively best answer.

5. Privacy and confidentiality

Organizations may want to use sensitive information when solving internal problems. Sending confidential business information to an external AI service could create privacy and security risks.

Any real implementation would need appropriate data-protection policies and technical safeguards.

6. Unequal benefits

AI may not benefit all employees equally. Jia et al. (2024) found that the positive effect of AI assistance on creativity was stronger for higher-skilled employees.

Therefore, organizations would need to consider training and accessibility so that AI does not increase existing differences between employees.

7. Measuring creativity

Creativity is difficult to measure objectively. A large number of ideas does not necessarily mean that the ideas are useful or original.

The evaluation of the system would therefore need several measures rather than relying on a single creativity score.

8. AI cannot replace human context

AI may generate an interesting solution without fully understanding an organization’s culture, employees, customers, resources, or ethical responsibilities.

Human employees are therefore essential for interpreting ideas and deciding whether they make sense in the real world.

The goal of this project is not to create an AI that replaces creative employees. Its purpose is to investigate whether AI can become a useful creative partner while preserving human agency and judgment.

What next?

The next stage of this project would be to develop a small prototype of the AI creative assistant.

A first prototype could use a large language model and a simple interface where employees enter a problem and receive structured creative prompts and alternative perspectives.

The prototype could then be tested through a small experiment comparing different conditions:

* Human-only creative problem solving
* Human + general AI assistance
* Human + structured AI creative collaboration

Participants could evaluate their ideas according to criteria such as originality, usefulness, feasibility, and diversity.

The project could investigate an important question:

Does the way employees collaborate with AI matter more than simply giving them access to AI?

In the future, the system could become more personalized. It could learn which types of prompts help an employee explore new perspectives without taking control of the creative process.

Another possible development would be to incorporate organizational knowledge. With appropriate privacy protections, the system could use internal documents, previous innovation projects, and organizational goals to provide more contextually relevant suggestions.

The project could also explore psychological and organizational factors such as psychological safety, trust in AI, AI transparency, employee self-efficacy, and AI-related anxiety.

Ultimately, the goal would be to develop a human-centered AI creativity system that helps organizations create better conditions for innovation while keeping human creativity, responsibility, and decision-making at the center.

Acknowledgments

This project was inspired by research on human–AI collaboration, employee creativity, generative AI, and creative problem-solving.

The main sources of inspiration include research by Jia et al. (2024) on AI and employee creativity, Lee and Chung (2024) on ChatGPT and creative idea generation, McGuire et al. (2024) on human–AI co-creation, and Heyman et al. (2024) on structured AI-supported creative problem-solving.

No external code, datasets, or copyrighted images are used in this project description. If code, datasets, images, or other materials are added in the future, their creators and licenses will be acknowledged appropriately.

References

Heyman, J. L., Rick, S. R., Giacomelli, G., Wen, H., Laubacher, R. J., Taubenslag, N., Knicker, M. S., Jeddi, Y., Ragupathy, P., Curhan, J., & Malone, T. W. (2024). Supermind Ideator: How scaffolding human-AI collaboration can increase creativity. Collective Intelligence, 3(4), 1–17. https://doi.org/10.1177/26339137241305117

Jia, N., Luo, X., Fang, Z., & Liao, C. (2024). When and how artificial intelligence augments employee creativity. Academy of Management Journal. https://doi.org/10.5465/amj.2022.0426

Lee, B. C., & Chung, J. (2024). An empirical investigation of the impact of ChatGPT on creativity. Nature Human Behaviour, 8, 1906–1914. https://doi.org/10.1038/s41562-024-01953-1

McGuire, J., De Cremer, D., & Van de Cruys, T. (2024). Establishing the importance of co-creation and self-efficacy in creative collaboration with artificial intelligence. Scientific Reports, 14, 18525. https://doi.org/10.1038/s41598-024-69423-2
