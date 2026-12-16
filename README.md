# ocean-vision

A fun project idea that serves as a medium for exploring unified embedded **system** engineering.  

## Inspiration
Exploring requirements-driven engineering. Can we standardize on english requirements as the first class "engineering language" that creates a common interface across engineering subfields, and allows one person to take on a full system engineering project?

# Components

## Product Design
Product Requirements Document.  
Interface to the desired product behavior and utility, based on the end user/customer's desires.  
Consumed by the system engineering domain.  

## Project Management
Project Management Requirements Document.  
Interface to the builder/team/organization's logistical (human / resource) constraints.   
Consumed by all other domains.  
Use the Projects tab of this repo to track work items.  

## System Engineering
System Requirements Document. (How does this differ from PRD?)   
Interface to the overall system behavior, desired functionality, and technical implementation.  
Consumed by the engineering subdomains. (this serves as the top level technical description of the whole system, and it should accomplish the Product Design, while meeting the logistical constraints of the Project Management domain).   
Manages the integration of the other engineering subdomains.   
Use the code section of this repo to save design and validation files.  

## Mechanical Engineering
Mechanical Requirements Document.  
Interface to the physical design of the system. Combining math, physics, and materials science to control energy and materials in the system, in order to create the desired product.   
Should enable the overall system function defined in the System Requirements Document.  
Use the code section of this repo to save design and verification files.  

## Electrical Engineering
Electrical Requirements Document.  
Interface to the electrical design of the system. Combines math and physics to enable the mechanical design of the system, to control energy and information, in order to create the desired product.  
Should enable the overall system function defined in the System Requirements Document.  
Use the code section of this repo to save design and verification files.  

## Software Engineering
Software Requirements Document.  
Interface to the software design of the system. Combines math, logic, and computer architecture to enable the electrical design of the system, to control information and system behavior, in order to create the desired product.   
Should enable the overall system function defined in the System Requirements Document.  
Use the code section of this repo to save design and verification files.  

# Moving From Requirements Documents to Tangible Engineering Outputs
## Abstracting Subdomain Engineering Problems into Fundamental Problems
AI agents can be leveraged to practically convert the requirement documents into engineering artifacts in each subdomain. A single engineer with solid technical foundations and problem solving skills can convert each requirement in each domain into a solvable problem statement, and then use AI agents to perform the technical implementation, and then verify the implementation meets the requirement. The engineer must also verify that each subdomain requirement implements the intended system engineering requirement. The engineer must also validate that the system requirements.   
The foundations of each engineering field is math, physics, and logic.   

### System Validation
The System Engineering Requirements must be validated against the Product Design Requirements.   
(seems not purely technical, requires human judgement).  

### Engineering Verification
Each Engineering Subdomain's Requirements must be verified against the System Engineering Requirements.   
(seems mostly technical, has potential to be automated with AI agent engineering).   


# Further Study and Resources
- NASA System Engineering resources (https://www.nasa.gov/reference/systems-engineering-handbook/)
- FDA engineering workflow regulations 
- FAA engineering workflow regulations
- Computer Networks: A Systems Approach
