# Lilith Nyx | CS 499 ePortfolio

Welcome to my Computer Science capstone ePortfolio for Southern New Hampshire University. This portfolio documents the work I completed throughout the Computer Science program and reflects the professional and technical growth I have made in software engineering, cloud development, and applied artificial intelligence.

## Professional Self-Assessment

Completing the Computer Science program at Southern New Hampshire University and building this ePortfolio as the capstone has strengthened both my technical ability and my ability to explain that technical work clearly. At the beginning of the program, I aimed to finish the degree and target a role in full-stack development. Over time, my goals expanded to include cloud engineering and machine learning/AI work because the coursework and project work showed that I am strongest when I can connect application design, data systems, and algorithmic performance together. This portfolio reflects that broader focus: it includes a secure full-stack application, a reinforced learning system, and a database layer designed for access control, performance, and maintainability.

The most important growth I have made is learning to reason across systems instead of only solving isolated problems. In earlier work, I often focused on whether a feature functioned in a single scenario. In this capstone, I learned to consider how authentication, data access, and decision-making logic interact and how a change in one layer impacts the rest of the system. That perspective is visible in the database and software design enhancements, where secure access controls and service-layer architecture were treated as core design requirements rather than final cleanup work. It is also visible in the algorithms work, where I measured performance with meaningful metrics rather than simply checking whether the model won the game.

One of the strongest skills I developed is communicating technical work for different audiences. The code review is designed for a manager or peer audience and explains the project at an appropriate level without assuming deep familiarity. My narratives are written to show why each enhancement mattered and what it demonstrated in professional terms. This is important in software engineering because effective communication is as necessary as technical competence. A design review, incident summary, or sprint update all require the ability to explain technical decisions clearly, honestly, and with context.

The work in this portfolio demonstrates that I can build, secure, and evaluate software at multiple levels. The Travlr Getaways enhancements show that I can implement authentication, authorization, and data-layer validation in a way that protects the application instead of simply layering on a patch. The algorithms enhancement shows that I can improve an existing model with accepted techniques, test the improvements against a meaningful baseline, and interpret performance beyond a binary pass/fail outcome. The databases enhancement shows that I can design a data layer that balances security, performance, and structure. Together these artifacts show that I am ready to contribute as a professional software engineer who understands both engineering discipline and potential business value.

## Code Review

My code review is embedded below. It explains the original system, identifies key design issues, and demonstrates the reasoning behind the improvements that were implemented.

<div style="text-align:center; margin: 2rem 0;">
  <iframe
    width="840"
    height="472"
    src="https://www.youtube.com/embed/q4b8hILs8yk"
    title="CS 499 Code Review"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
</div>

## Enhancement One: Software Design and Engineering – Travlr Getaways

### Original Artifact
The original Travlr Getaways project focused on implementing a travel application with CRUD functionality, but it did not adequately secure access to the API. The app allowed requests to create, modify, and delete data without verifying that a client was properly authenticated or authorized.

### Enhanced Artifact
I enhanced the application by adding JWT-based authentication, bcrypt password hashing, and a service-layer architecture to separate HTTP concerns from business logic. I also introduced role-based access control so that user privileges were validated consistently rather than trusting the client to submit the correct data.

### Narrative
This enhancement demonstrates software design and engineering because it moved the application from a flat, insecure feature implementation into a layered, production-style architecture. Instead of allowing handlers to directly manipulate data, the request flow was structured around authentication, authorization, and service logic. This improved the maintainability of the codebase and demonstrated the ability to secure an application at the design level rather than only patching symptoms in a final pass.

### Skills and Outcome Alignment
This work demonstrates strong software engineering fundamentals, secure application design, and the discipline of building scalable systems that are defensible in professional environments. It aligns directly with the program outcomes for software engineering, security, and the ability to design systems that protect data and users.

## Enhancement Two: Algorithms and Data Structures – Deep Q-Learning Maze Agent

### Original Artifact
The original maze agent was based on a deep Q-learning implementation that used standard reinforcement learning techniques but had limitations in how memory and learning targets were managed. The original implementation had fewer safeguards for efficient sampling and could be biased when evaluating action values.

### Enhanced Artifact
I enhanced the agent using a prioritized replay strategy and a Double DQN approach to improve stability and learning quality. I also added a benchmark using A* pathfinding with a Manhattan-distance heuristic so that the learned policy could be compared against a known optimal baseline instead of only being judged by whether it won the maze.

### Narrative
This enhancement shows the importance of algorithmic reasoning beyond simple success. The agent still achieved a strong win rate, but the deeper evaluation showed that the enhanced model produced more efficient behavior relative to the heuristic benchmark. The project demonstrates my ability to improve learning quality, reason about policy performance, and select metrics that match the claim being tested.

### Skills and Outcome Alignment
This enhancement highlights data structures, algorithm design, and performance analysis. It shows the ability to improve an existing solution with mathematically grounded techniques and to evaluate the result in a meaningful way. This aligns closely with the program outcomes focused on algorithmic thinking, performance optimization, and evidence-based software improvement.

## Enhancement Three: Databases – Travlr Getaways MongoDB Layer

### Original Artifact
The original database layer did not adequately enforce authorization or validate data at the model level. The application was not fully structured to ensure that the system consistently applied the same rules across requests.

### Enhanced Artifact
I enhanced the MongoDB layer by structuring the data model to reflect user roles and permissions, implementing secure access flows, and strengthening validation around data operations. The database layer was treated as part of the security boundary instead of simply a place to persist information.

### Narrative
This enhancement demonstrates that databases are not just storage containers; they are part of the application’s security model and performance strategy. By designing the data layer to support access control and safer operations, I showed that the system could enforce rules consistently and reduce reliance on client behavior. It reflects the professionalism of designing secure, maintainable data systems rather than trusting application logic alone.

### Skills and Outcome Alignment
This work demonstrates database design, schema validation, and secure data handling. It directly aligns with the program outcomes that emphasize effective data modeling, systems design, and the ability to build reliable software that protects information and supports application integrity.

## Program Outcome Alignment

This portfolio demonstrates the five major Computer Science program outcomes through the integrated work across the artifacts:

- Software Design and Engineering: shown through the layered architecture and secure service design in Travlr Getaways.
- Algorithms and Data Structures: shown through the prioritized replay and Double DQN enhancement in the maze agent.
- Databases: shown through the MongoDB layer improvements and data-model enforcement in the travel application.
- Security: shown through authentication, authorization, and validation in the application and data layers.
- Professional Communication and Evidence-Based Analysis: shown through the code review, narrative explanations, and the self-assessment that ties the work together.

## Links

- [GitHub Profile](https://github.com/Ha1oFan4Life)
- [LinkedIn](https://www.linkedin.com/in/lilith-nyx)
- [CS 499 Code Review Video](https://youtu.be/q4b8hILs8yk)

## Conclusion

This ePortfolio brings together the original and enhanced artifacts, the code review, and the professional narratives that explain how the work demonstrates both technical competence and career readiness. The final result reflects a disciplined, well-reasoned engineering portfolio that aligns with the expectations of the Computer Science program and the professional standards required for communication, security, and software development.

