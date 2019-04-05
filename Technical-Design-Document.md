# cmd20py Technical Design Document

## Revision History

|Version|Date|Description|Author|
|-------|----|-----------|------|
| 0.5 | 2019-04-05 | Documented all technical design document revisions so far | Luke Short (ekultails) |
| 0.4 | 2019-04-02 | Added diagram/flowchart | Luke Short (ekultails) |
| 0.3 | 2019-03-22 | Added team members | Luke Short (ekultails) |
| 0.2 | 2019-03-18 | Design overview started | m33k |
| 0.1 | 2019-03-02.2 | Introduction started | m33k |
| 0.0 | 2019-03-02.1 | Initial draft | m33k |

---   

### 1. Introduction
  - 1.1 Purpose
    - The purpose of this document is to outline the technical design of cmd20py. cmd20py is virtual dice application.
  - 1.2 Scope
    - The cmd20py application provides end users with a random pair of numbers without the need of physical dice. 
  - 1.3 Document Organization
    - |Document Organization||
      |------------|-----|
      |Introduction|Provides brief information regarding this document and the application |
      |Design Overview|Provides approach, architecture goals, principles and patters for the application|
      |Diagram|Visual representation of the application stack and how components talk together|
      |Application Architecture|Application stack description|
      |Database Architecture|Database backend stack description|
      |Deployment|How to deploy the application|
      |Troubleshooting|Issues and work-around|
  - 1.4 Team Members
    - | Member | Role |
      | --- | --- |
      | Luke Short (ekultails) | Team Lead, Developer |
      | m33k | Developer |

### 2. Design Overview
  - 2.1 Approach
    - The approach taken to bring this project from idea to a working application.
      - Requirements: The App must meet the following requirements:
        - Be able to randomly present two numbers within the integers 1-6 to represent six sided die.
        - Be written in Python 3.x
        - Include an API
      - Design: Basic design of cmd20py
        - Create class to generate two integers between 1-6
        - Prompt user to roll the dice
        - If the user agrees to roll the dice, print the two integers
        - Store the following in a database: Two numbers generated, date, and time (can be used later to generate reports)
      - Database: Database design
        - DB Name: diceappdb
        - DB tables:
          - num_pair?
        - Rows of num_pair
          - id
          - nums
          - date
          - time
      - Interface
        - REST API should be able to present the following information via an endpoint
          - Two numbers generated, date, and time
          - Generate two numbers, 
            - and if API is used to generate, log IP and username.
  - 2.2 Architectural Goals and Constraints
    - The goals of this app is to provide a user with a virtual way of rolling dice while being able to keep track of what two numbers were given and when. The constraint this application solves relates to using physical dice, where someone would need to keep track of the numbers by hand. By storing the number pairs in a database, all users can focus on the game they are playing.
  - 2.3 Guiding Principles
    - 2.3.1  Ease of use
      - Ease of use provides the user with a simple to use application without the need to read a manual. The application should also be easy to deploy and maintain.
    - 2.3.2 Flexible
      - The application should be flexible and be able to adapt for different use cases and utilize new technologies.
    - 2.3.3 Standards-Based
      - The application will comply with an official programming language, Python. It will also comply with industry standards such as HTML5
  - 2.4 Design Patterns
    - WIP (Needs to be discussed)
    - 
    
### 3. Diagram

![](https://github.com/ekultails/cmd20py/blob/master/cmd20py_diagram.png)

### 4. Application Architecture

### 5. Database Architecture

### 6. Deployment

### 7. Troubleshooting


#### Appendix A: Acronyms, Abbreviations, Terms, and Definitions

#### Appendix B: Products & Tools

#### Appendix C: Configuration Files




- Note: This TDD is based off of a [sample TDD from Deliotte](https://www.sampletemplates.com/business-templates/design-document.html) which was use to learn more about writing TDD before an application is built. We do not claim it as our own TDD template design.

