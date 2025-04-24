Theoretical Section:

Extreme Programming (XP) is an agile development method designed to achieve speed and simplicity by following strict rules and guiding values. XP relies on short development cycles, continuous testing, and close collaboration. The focus is on user feedback and short release cycles, which make the process flexible and adaptable to real-time client needs.
A Bit of History:

    Creator: Kent Beck, one of the leading software development experts known for his contributions to development methodologies.

    Developed: XP was created in the 1990s as a response to the need for faster and higher-quality software development processes. The initial inspiration came from Beck's experiences working on projects that emphasized close collaboration and quick changes.

    Agile Software Development Method: XP is one of the most popular Agile methods. Its main goal is to make software development flexible, high-quality, and well-adapted to changing client needs. XP focuses on small iterations, continuous code development, and close collaboration within the team.

Challenges in Implementation

image.png

    Requires High Discipline: XP demands strict adherence to practices like pair programming, continuous integration, and frequent releases. Not all teams are ready for such a high level of discipline.

    Intensive Communication: XP assumes close collaboration within the team and with the client. This can be challenging for remote teams or limited client communication.

image.png
Focus on Development

    XP focuses primarily on technical development: high code quality, refactoring, testing, and iterations. Less attention is given to project management or the needs of larger organizations, making Scrum or Kanban more often preferred.

    For leaders looking for clear structure and control, Scrum's framework (sprints, roles, artifacts) is more attractive.

Not Suitable for Large Projects

    XP works best in small teams (3–10 people) because it requires close communication. Implementing XP in larger teams or complex organizational structures can be very difficult.

    In large projects with many stakeholders, Scrum or SAFe (Scaled Agile Framework) offer a more structured approach.

image.png
Challenges in Understanding Practices

    Many XP practices, like pair programming, create skepticism in teams and organizations:

        Pair programming may seem inefficient because one task requires two people to participate.

        Continuous code refactoring and writing unit tests may seem unnecessary if the company does not understand the importance of code quality.

Limited Adaptation to Hybrid Methods

image.png

    Modern projects often use hybrid methods (e.g., Scrum + Kanban). XP is less flexible in this regard and is challenging to combine with other approaches.

    Scrum provides a more understandable and structured process with its roles and artifacts.

When XP is Relevant:

    In small team projects, where there are high technical demands.

    Projects where code quality is critically important.

    Projects where requirements change frequently and quick adaptation is needed.

XP Core Values

image.png

    Simplicity

        Always seeking the simplest and most efficient solution that meets needs. Simplicity helps avoid excessive complexity and focus on the essential features.

    Communication

        XP emphasizes quick and open communication, allowing team members to discuss issues and find solutions together. Problems are solved faster when the entire team is involved and responds promptly.

    Feedback

        Developers are in constant contact with clients and receive feedback on each new version. XP applies frequent releases to ensure continuous development and improvements.

    Courage

        The team needs the courage to be open about progress and potential issues. If a task doesn't go as planned, the team takes responsibility and adjusts its approach.

    Respect

        Mutual respect among team members and clients is crucial for effective collaboration. XP values the contribution of each member and fosters trust.

XP Core Principles

image.png

    Rapid Feedback

        Team members understand and immediately respond to the feedback received.

    Assumed Simplicity

        Developers focus on the task at hand and follow YAGNI (You Ain’t Gonna Need It) and DRY (Don’t Repeat Yourself) principles.

    Incremental Changes

        Small changes to the product, made step-by-step, work better than large changes made all at once.

    Embracing Change

        When the client believes the product needs changes, programmers support that decision and plan how to implement new requirements.

    Quality Work

        A well-working team produces valuable software and takes pride in it.

5 Phases of XP and Iterative Development Cycle
1. Planning

    Client meets the development team and shares requirements in the form of user stories that describe the desired outcomes and help understand the needed functionalities.

    Estimation: The team evaluates user stories and creates a release plan for smaller iterations, each covering a necessary functionality part.

    Spikes – when a user story is difficult to estimate, short research periods are used to gather the required information.

2. Design

    Simplicity: XP emphasizes that design must be clear and structured. This avoids complexity and duplication while focusing on the essential.

    Well-thought-out design adds logic to the project and structures it.

3. Coding

    Coding standards – all team members follow a unified coding style.

    Pair programming – two developers work together at one computer, alternating roles between writing and reviewing code.

    Continuous integration – code is integrated regularly to detect errors early.

    Collective ownership – all team members are responsible for the entire code.

4. Testing

    Test-driven development (TDD): each function is tested with unit tests to ensure it works as expected.

    Acceptance tests: client-run tests to verify that the system meets business requirements.

5. Listening

    Continuous communication – participation of clients and project managers ensures the team understands client needs and adapts the system to changes and demands.

image.png
12 XP Practices

    Planning Game – Used to set plans and define goals.

    Client Tests – Tests created by the client to ensure new features meet the requirements.

    Small Releases – Regular releases to receive continuous feedback.

    Simple Design – Only the necessary functionality is added to the design.

    Pair Programming – Two developers work together on the same computer to ensure quality.

    Test-Driven Development (TDD) – Code is written to pass tests, ensuring high quality.

    Refactoring – Continuously improving code structure and removing excess parts.

    Collective Ownership – All developers are responsible for the entire code.

    Continuous Integration – Code is integrated multiple times a day.

    Sustainable Pace – Work is paced to avoid overload.

    Metaphor – Shared understanding of the team’s operating principles.

    Coding Standards – A unified coding style that makes code understandable to everyone.

Theoretical Task 5: Grouping the 12 XP Practices

Task: Group the 12 XP practices into three categories:

    Collaboration and Teamwork Practices

    Code and Development Quality Practices

    Project Management or Planning Practices

image.png
Code Refactoring

XP teams use refactoring to deliver well-designed and business-value-providing software in each short iteration. The goal of this technique is to continuously improve the code, removing redundant parts, unnecessary functions, and increasing code cohesion, while decentralizing elements. An XP member would advise keeping the code clean and simple so that it can be easily understood and modified if needed.

image.png
Theoretical Appendix: ERD (Entity-Relationship Diagram) in the XP Context

Why ERD Fits in XP?

Extreme Programming (XP) focuses on fast development and close collaboration. To ensure the entire team (including clients) understands the system’s data model early in development, visual data structure representation is very important. ERD diagrams help achieve this.
What is ERD (Entity-Relationship Diagram)?

ERD is a visual representation showing how data entities are related.
ERD represents:

    Entities – e.g., "User", "Order", "Product"

    Attributes – e.g., "username", "email", "price"

    Relationships – e.g., "user makes orders", "product belongs to a category"

XP and ERD Intersections:
XP Practice	How ERD Helps
Planning Game	ERD helps quickly model data structures arising from user stories.
Simple Design	ERD helps avoid unnecessary complexity – only necessary entities and relationships!
Client Tests	ERD enables the client to confirm that data meets their expectations.
Refactoring	The visual data model helps understand what to change and how.
Collective Ownership	All team members can understand ERD – easy data overview.
ERD Core Components
Symbol/Element	Explanation
Entity	Data object (e.g., User, Order)
Attribute	Descriptive property (e.g., name, created_at)
Relationship	Connection between two entities (e.g., User -> makes -> Order)

Independent Task: "E-Shop Data Model ERD"

    In the e-shop, there is a customer who can place orders.

    Each order contains one or more products.

    Each product has a price, name, and category.

    The customer can pay for the order, and the payment has a date, amount, and status.

    The order has a shipping address and date.

    Each product belongs to a category (e.g., "electronics", "clothing").

    Optionally, add a connection to stock, tracking product availability.

Practical Section: Creating a News Generator

Goal: Build a simple news generator that creates random news based on user-selected topics. The structure of the application should be clear and simple, so it can be quickly modified and improved according to XP principles.

Steps:

    User Stories:

        "As a user, I want to see news about technology."

        "As a user, I want to filter news by category."

        "As a user, I want to read the most recent news first."

    Set up Small Releases: Develop one category at a time (e.g., technology, sports) and release frequently for feedback.

    Pair Programming: Work with another developer to build each feature.

    Test-Driven Development (TDD): Write unit tests for the generator to ensure correct functionality.

    Refactor: Keep code clean by eliminating redundancy and improving design.