# SSD Comms Framework

### Extend this project to build your Team based Application ###

#### Each team should share a single repository (see workflow below).

---

## TEAM NAME: <_insert team name_>

| **Team Member**        | **Student ID** | **Team Role**                                  | **Contribution Branches**          |
|:----------------------:|:--------------:|:-----------------------------------------------|:-----------------------------------|
| Suridh K.C.            | 11345        | Team Manager / System Architect / Designer     | `documentation`, `main`            |
| Suyog Khadka           | <_ID_>         | Client-Side Programmer                         | `client`                           |
| Supran Bajracharya     | <_ID_>         | Server-Side Programmer                         | `server`                           |
| Bishesh                | <_ID_>         | Automated Test Engineer                        | `testing`                          |

---

## APPLICATION NAME : BMI Calculator

### Application Description :

The BMI Calculator is a client-server application written in Java, built by extending the SSD Comms Framework.
A user logs in with a name or ID, then enters their age, gender, height and weight (in metric or US units) using the
client. The client sends the data to the server, which validates it, calculates the Body Mass Index (BMI) and returns
the result to the client.

The system provides:

* BMI value and classification (Underweight, Normal, Overweight, Obese), with a colour-coded visual indicator
* Healthy BMI range and healthy weight range for the user
* Weight-for-age and height-for-age percentiles for ages 8 to 19 (CDC growth charts)
* Ponderal Index
* Saved BMI history for each user, with the date and time of every calculation, which can be viewed and deleted
* Clear/reset, print and downloadable report on the client

Supported ages are 8 to 95. BMI is a screening tool only and is **not** a medical diagnosis.

### Components

| **Component** | **Location**                         | **Description**                                              |
|:--------------|:-------------------------------------|:-------------------------------------------------------------|
| Server        | `src/BmiApp/server`                  | Validation, BMI calculation, percentiles, history storage    |
| Shared protocol | `src/BmiApp/protocol`              | Enums shared by client and server (order must never change)  |
| Client        | `src/BmiApp/client`                  | Swing GUI with Calculator, Results and History tabs          |
| Server tests  | `src/BmiApp/server` (JUnit tests)    | Automated JUnit tests acting as a dummy client               |
| Documents     | `docs`                               | PRS, protocol specification, design, UML, reviews, UAT       |

### How to run

**Requirements:** Java 21 or newer.

1. Start the server: run `BmiApp.server.BmiServer` (settings are in `server.properties`; default port is 2048).
2. Start the client and enter a name or ID (1 to 32 letters, digits, `-` or `_`).
3. To stop the server, stop the running process.

### Project deliverables and status

Status key: **Done**, **In progress**, **To do**. Update this table as work is completed.

#### Suridh K.C. (Team Manager / System Architect / Designer), branch `documentation`

| **Deliverable**                                                     | **Location**        | **Status** |
|:--------------------------------------------------------------------|:--------------------|:-----------|
| Project Requirements Specification (PRS)                            | `docs`              | Done       |
| Communication Protocol and Message Format Specification (final)     | `docs`              | To do      |
| Git repository, branches and README                                 | repository          | In progress |
| Meeting notes, decisions and task allocation log                    | `docs`              | To do      |
| System Architecture and Design Document (with client interface design) | `docs`           | To do      |
| UML class diagrams (client and server, matching the final code)     | `docs`              | To do      |
| UML sequence and state diagrams                                     | `docs`              | To do      |
| Code quality review reports (client, server, tests)                 | `docs`              | To do      |
| User Acceptance Test (UAT) plan                                     | `docs`              | To do      |
| UAT results, defects and fixes                                      | `docs`              | To do      |
| Final PRS coverage check (all 28 features)                          | `docs`              | To do      |
| Individual presentation slides (about 5 minutes)                    | MyBeckett           | To do      |

#### Suyog Khadka (Client-Side Programmer), branch `client`

| **Deliverable**                                                                              | **Location**                | **Status** |
|:---------------------------------------------------------------------------------------------|:----------------------------|:-----------|
| Swing GUI: Calculator, Results and History tabs, colour scale, clear, print, report download | `src/BmiApp/client`         | Done (first version) |
| Rewrite the connection layer to use the SSD Comms Framework (`Client`, `DataChannel`)        | `src/BmiApp/client`         | To do      |
| Use the shared `BmiApp.protocol` enums in the same order as the server                       | `src/BmiApp/client`         | To do      |
| Login first, keep one connection open, handle error text such as `E03: ...`                  | `src/BmiApp/client`         | To do      |
| History: fetch full details with `GET_RECORD`; show healthy weight as numbers in the user's unit | `src/BmiApp/client`     | To do      |
| Match port (2048) and user-ID rules (letters, digits, `-`, `_`, 1 to 32 characters)          | `config`, `Validator`       | To do      |
| Switch off the fake server (`use.fake.server=false`) and test with the real server           | `config.properties`         | To do      |
| Complete JavaDoc and regular commits (one commit per class)                                  | `client` branch             | To do      |
| Individual presentation slides (about 5 minutes)                                             | MyBeckett                   | To do      |

#### Supran Bajracharya (Server-Side Programmer), branch `server`

| **Deliverable**                                                                      | **Location**            | **Status** |
|:-------------------------------------------------------------------------------------|:------------------------|:-----------|
| Server: login, calculate, history list, get, delete, delete all                      | `src/BmiApp/server`     | Done (first version) |
| Validation, BMI, ranges, percentiles (CDC data) and Ponderal Index                   | `src/BmiApp/server`     | Done       |
| File-based history storage per user                                                  | `src/BmiApp/server`     | Done       |
| Draft protocol document                                                              | `docs`                  | Done (draft) |
| Fix record IDs so they are never reused after a delete                               | `FileHistoryStore`      | To do      |
| Skip a corrupt history line instead of failing the whole history (log it)            | `FileHistoryStore`      | To do      |
| Agree one category rule for children with the Team Manager                           | `BmiCalculator`         | To do      |
| Complete JavaDoc for all public and package-level methods                            | `src/BmiApp/server`     | To do      |
| Test mode: allow a different port and a temporary history folder                     | `BmiServer`             | To do      |
| Keep the protocol document in step with any code change                              | `docs`                  | To do      |
| Individual presentation slides (about 5 minutes)                                     | MyBeckett               | To do      |

#### Bishesh (Automated Test Engineer), branch `testing`

| **Deliverable**                                                                                   | **Location**        | **Status** |
|:--------------------------------------------------------------------------------------------------|:--------------------|:-----------|
| JUnit test class extending `ServerTest`, using a temporary history folder                         | `testing` branch    | To do      |
| Protocol tests: login required first (E02), invalid user ID (E01), all error codes E01 to E08     | `testing` branch    | To do      |
| Validation tests: age limits 8 and 95, height and weight limits, unit mismatch (E06)              | `testing` branch    | To do      |
| Calculation tests: BMI boundaries 18.5, 25.0 and 30.0, US-to-metric conversion, Ponderal Index     | `testing` branch    | To do      |
| Child tests (ages 8 to 19): percentiles and categories; "Not applicable for adults" for age 20+   | `testing` branch    | To do      |
| History tests: save, list, get, delete one, delete all, record not found (E07)                    | `testing` branch    | To do      |
| Privacy test: one user cannot see another user's records                                          | `testing` branch    | To do      |
| Protocol violation test: send the wrong type and confirm the server carries on                    | `testing` branch    | To do      |
| Test report with results (passes and failures)                                                    | `docs`              | To do      |
| Individual presentation slides (about 5 minutes)                                                  | MyBeckett           | To do      |

#### Whole team

| **Task**                                                                              | **Status** |
|:--------------------------------------------------------------------------------------|:-----------|
| Agree and approve the final protocol document                                         | To do      |
| Integration test: real client with real server                                        | To do      |
| Every member commits regularly to their own branch with clear commit messages         | In progress |
| Every member fills in the sources table (including any AI or tutorial help)           | To do      |
| Merge all branches into `main`, and check the final project runs                      | To do      |
| Prepare for the team presentation (about 20 minutes in total, 5 minutes each)         | To do      |
| Submit to MyBeckett: zip of own artefacts, Git repository link and slides (week of 11 January 2027) | To do |

---

By submitting this work you are confirming that the work in this repo is your own, with all credit given to any sources of help.
Such sources might include software tools, internet tutorials/references, AI.

#### PLEASE FILL IN THE TABLE BELOW WITH ALL SOURCES ####

|                           **Title**                            |   **Link / Ref**   |
|:--------------------------------------------------------------:|:------------------|
|                SSD Comms Framework (provided on MyBeckett)     |   Module repository provided by the module leader   |
|     CDC 2000 Growth Charts: LMS parameter data files           |   https://www.cdc.gov/growthcharts/percentile_data_files.htm   |
|     cdcanthro package data (source of `data/cdc_lms.csv`)      |   https://github.com/CDC-DNPAO/cdcanthro   |
|     NHS BMI calculator for adults (BMI categories)             |   https://www.nhs.uk/health-assessment-tools/calculate-your-body-mass-index/calculate-bmi-for-adults   |
|     Tutorial: Get started with JUnit                           |   https://www.jetbrains.com/help/idea/junit.html   |
|     Socket Javadoc                                             |   https://docs.oracle.com/javase/8/docs/api/java/net/Socket.html   |
|     Java Swing tutorial (client GUI)                           |   https://docs.oracle.com/javase/tutorial/uiswing/   |
|     **AI assistant (Claude, by Anthropic)**                    |   Used by <_member name(s)_> for: project requirements document drafting, code review feedback and planning. <_Each member: add what you used it for, or delete this row if you did not use AI._>   |
|                                                                |      |

You are also confirming that you have read and understood the regulations relating to [academic honesty](https://www.leedsbeckett.ac.uk/student-information/academic-skills-and-advice/academic-honesty/).

---

## IMPORTANT: PLEASE READ

This repository contains the starting point for your team based application.

You should begin by examining the classes provided to gain an initial understanding of the framework.

Within the `src` folder you will find the following packages -

+ `App` - this contains the core supporting classes. You will typically not need to edit these classes.
+ `StarterApp` - this contains example classes that you will probably extend to build your application.
+ `BmiApp` - our BMI Calculator application (server, shared protocol and client).


### Sample Applications

There are two sample applications, provided as separate branches within this repository. It is recommended you examine each of these in order to understand how to use the API of the framework. When you checkout these branches you should see a package containing the additional classes used to implement the application.

1. `ConversionApp` - an application for converting between metric and imperial values.
2. `FileStorageApp` - an application for remote storage of files.

To checkout a branch, either use the option in the IDE's git/vcs menu, or use the following at the command line -

`git checkout ConversionApp`

or

`git checkout FileStorageApp`

### Workflow

Since this is a team based project all members of a team should share a single repository, managed by the ***team manager***.

Given that each team member has a distinctive role, development work is done on separate branches -

1. `server` - code for the _server_ component.
2. `client` - code for the _client_ component.
3. `testing` - code for the automated testing.
4. `documentation` - designs, protocol specifications, evidence of code reviews etc.

These branches are periodically merged into the `main` branch for testing and integration purposes, using pull requests for code review and merging under control of the ***team manager***.

Meaningful messages must be included in every commit to a development branch (for example "Add age validation to server"), since this is examined during marking of the work.

---
### Please use the Discussion Forum on the VLE for questions. ###