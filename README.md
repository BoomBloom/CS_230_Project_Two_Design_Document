
# CS 230 – Module Eight Journal: Portfolio Reflection

---

## The Gaming Room – Software Design Document

This repository contains the completed software design document developed for The Gaming Room client as part of CS 230: Software Design at Southern New Hampshire University. The document covers the full design lifecycle for a web based version of their multiplayer drawing game, *Draw It or Lose It*, including platform evaluation, architecture recommendations, and design pattern rationale.

---

## Reflection

### Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The Gaming Room is a game studio that currently distributes their trivia-style drawing game, *Draw It or Lose It*, exclusively as an Android application. They engaged Creative Technology Solutions (CTS) to design a web based version of the game that could be served to players across all major platforms   Windows, macOS, Linux, iOS, and Android  through a standard browser, without requiring any platform specific installation. The core technical requirements were that the application enforce unique game and team names across all active sessions, support multiple concurrent users from a single shared game service, and be deployable on a Java capable server environment accessible over the web.

---

### What did you do particularly well in developing this documentation?

The section I executed most effectively was the Recommendations section. Rather than providing generic observations, each recommendation is tied directly back to the client's stated requirements. For example, the choice of Linux as the server platform is connected to its native support for Tomcat and Nginx, its zero licensing cost, and its scalability characteristics  all factors that matter specifically for a concurrent, multiplayer game. The security recommendations similarly reference the concrete attack surface of a web-exposed application rather than listing security practices in the abstract. This specificity makes the document useful as a decision-making artifact, not just a description.

---

### What about the process of working through a design document did you find helpful when developing the code?

Working through the design constraints section first forced me to think about the Singleton pattern not as a pattern I was implementing for its own sake, but as a direct consequence of a real constraint: multiple instances of the game service would allow two users to create identically named games in separate memory spaces, violating the uniqueness requirement. Articulating that in prose before touching the code made the architectural rationale clear. When I wrote `GameService`, the private static instance field and `getInstance()` method weren't arbitrary choices  they were the implementation of a constraint I'd already reasoned through. The design document acts as a checkpoint that separates the *why* from the *how*.

---

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the Requirements section. As the document currently stands, the requirements are described implicitly throughout the Executive Summary and Design Constraints rather than enumerated explicitly in their own section. A cleaner revision would list each business requirement (unique game names, multi platform access, no client installation) and each technical requirement (Java back end, servlet container, browser compatible front end) as discrete, numbered items. This would make traceability more direct: a reader could follow each design decision in the Evaluation or Recommendations sections back to a specific numbered requirement, which is standard practice in professional software documentation.

---

### How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

The Gaming Room's users   the players   need to access the game instantly from whatever device they have, without friction. That need directly shaped the platform recommendation: a responsive browser based front end means no app store, no install, no platform gatekeeping. The client's need for unique names and consistent game state shaped the Singleton pattern choice for `GameService`. If I had ignored user needs and designed only for technical elegance, I might have distributed game state across multiple service instances for scalability without accounting for the synchronization problem that would create. Keeping user needs central prevents that kind of inside out design   where the architecture is clean but the experience breaks.

---

### How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

My approach followed a constraints first sequence: identify what the system must not do or cannot allow, then derive the architecture from those constraints rather than selecting patterns and fitting the problem to them. The Singleton and Iterator patterns emerged from the uniqueness constraint, not the other way around. For future projects, I would continue this sequence and add two practices I would sharpen: writing explicit requirement to decision traceability so any stakeholder can follow the reasoning chain, and prototyping the most architecturally risky component early   in this case, concurrent session management   rather than treating it as a later implementation detail. Design documents are most valuable when they surface those risks before a single line of production code is written.
