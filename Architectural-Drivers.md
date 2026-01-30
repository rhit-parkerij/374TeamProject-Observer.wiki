Architectural Drivers
Design Purpose:
Factor 1: Project Cycle
We are doing this architecture design as part of an assigned class project. The goals are to enhance a linter while providing a great design from following CSSE 374 software standards.
Factor 2: Greenfield/brownfield system
We are using more of a brownfield system (dealing with an existing system and building upon it). We are taking ASM conditions and expanding upon them to make a better linter for promoting the standards of patterns.
Factor 3: Novel/mature domain 
Dealing with more of a mature domain.

Quality Attributes:
High Priority:
	* Learning
* 	Efficiency
* 	Error Minimizing
* 	Regression
* 	Isolation
* 	Cohesion
* 	Flexibility
* 	Defer Binding
Medium Priority:
-	Learnability
-	Peak Load
-	Latency

Low Priority:
•	Audit Trail
•	Feedback
•	Authentication
•	Software Failure
Primary Functionality:
The user passes a list of classes and specifies what linter procedures to run on them. The system prints recommendations/warnings/violations with descriptions. 
Architectural Concerns:
General Concern:
•	Establish overall system structure: Use 3-Layer architecture
•	Organization of code base: Maven standard directory layout with clear package hierarchy
Specific Concern:
•	Exception management: Wrap ASM exceptions in domain specific exceptions
•	Dependency management: Maven handles external dependencies. Internal dependencies flow top-down through layers

Constraints:
Technical Constraints:
•	Language: Java 11 or higher
•	Build tool: Maven
•	Bytecode Library: ASM 9.9
•	Testing: JUnit
Non-technical Constraints:
•	Project is limited to four weeks; contains weekly progress reports
Reference Architecture
Rich Client Application:
•	Local processing: All bytecode analysis happens on the client machine
•	No Server Required: Because much of the processing load is offloaded to the client machines, the server does not need as much processing power as in a thin-client model, which can result in cheaper server infrastructure. 
•	Offline Functionality: Work entirely offline with local class files. 
