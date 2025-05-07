## Bubonic Brotherhood

- Daily stand-ups take place at 9:30 with a 5-minute tolerance.
  - If there is a lecture, the stand-up is moved, when after it is finished.
  - Stand-ups need to be documented in the stand-up channel on Discord.
- Tuesday and Thursday are lab-days, and attendance is expected.
  - During other days attendance is encourage, but not mandatory.
- From Monday through Thursday, each team member is expected to make 6 working hours every day.
- Lunch is from 12:00 to 13:00

## The Team

| Student name        | Student nr | Preferred team role             | Strengths                                                                                | Weaknesses                                                                                                                                             |
|---------------------|------------|---------------------------------|------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ferri de Lange      | 210166     | Graphics Programmer / Team Lead | - Vulkan - C++ - Making decisions - Hyper fixation                                       | - Overstimulation                                                                                                                                      |
| Lon van Ettinger    | 223052     | Graphics Programmer             | - Research - Eager to learn (and fairly fast) - Flexible                                 | - A lot on my plate (still have a year 2 retake ongoing) - Not very vocal on my wishes and not confident - Easily distracted/staring into the distance |
| Santiago Bernardino |            | Engine and Tools Programmer     | - Reliable - Versatile skillset - Good at fixing bugs                                    | - m_badAtFollowingConventions - Takes initiative without team consultation                                                                             |
| Leo Hellmig         | 220383     | Engine and Tools Programmer     | - Eager to learn - flexibility                                                           | - Still need to do Y2 retake - Role identity - Low motivation leads to low productivity                                                                |
| Rares Dumitru       | 220421     | Graphics / Engine               | - Flexible (done engine and graphics previously) - Open to learn new stuff               | - Tend to overcomplicate implementations - Tend to pick up harder topics just for fun (ray tracing )                                                   |
| Luuk Asmus          | 224822     | Graphics / Engine               | - Fast learner - Flexible                                                                | Can find it hard to focus long times Can be a bit sloppy sometimes I don’t always care as much about certain things                                    |
| Marcin Zalewski     | 220549     | Graphics / Engine               | - Prioritization - Decision making                                                       | - Long travel time to campus                                                                                                                           |
| Lars Janssen        | 220015     | Graphics Programmer             | - Flexible (through prior experience in the domain) - Weighing pros and cons for choices | - Need to be intrinsically motivated - I do a lot of things outside of school which sometimes bleed into the project work                              |

## Roles Description

| Producer                                                                                                                                                     | Lead                                                                                                               | Member                                                                                             |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| “The Scrum Master(SM) is accountable for establishing Scrum [...] They do this by helping everyone understand Scrum theory and practice,” (Scrum.org, 2020). | Maintain, update and prioritize the product backlog.                                                               | Break down sprint goals into practical sub-tasks, and update and maintain these during the sprint. |
| Make sure daily stand-ups, reviews, and planning happen in good order.                                                                                       | Maintain creative direction of the project and make sure that everyone is aware of creative goals and constraints. | Work with the multi-disciplinary strike team to complete user- stories.                            |
| Monitor that the Github project remains tidy and up to date.                                                                                                 | Review when user stories are done.                                                                                 | Maintain build quality at every step.                                                              |
| Makes sure the Leads maintain, update and prioritize the backlog, especially to prepare the sprint planning.                                                 | Formulate and communicate team responses to stakeholder feedback.                                                  |                                                                                                    |
| Host sprint retrospectives.                                                                                                                                  | Be hands-on in development.                                                                                        |                                                                                                    |
| Find and remove impediments for the team.                                                                                                                    |                                                                                                                    |                                                                                                    |
| Deliver sprint report.                                                                                                                                       |                                                                                                                    |                                                                                                    |

## Scrum

- **Sprints** start on Mondays and end on Thursdays, spanning 2 weeks.
- **Sprint Planning** happens on the Tuesday of the start of sprint, after the sprint retrospective.
  - Setting Sprint Goals.
  - Setting weekly priorities (team and individually)
  - Setting rough time estimates either in story points
  - Setting tasks as issues in GitHub
  - All tasks should have acceptance criteria added to them in the form of a checklist
- **Peer Reviews**: happens in week 4 and 7 on campus.

## Codecks

- The Decks are Epics, the Hero Cards are User Stories and the sub-cards attached to them are tasks.
- Each task needs to have a description, Conditions of Satisfactions and an estimated effort point when created.
- User Story Example: As a …., I want this feature because, … .

## Communication

- If a team member is delayed or not attending, they will notify the team through Discord channel #attendance or another form of communication before the start of the workday, preferably the day before.
- Meetings will continue like usual when someone is not attending, and if decisions regarding the project are made, it is possible that they will be made without that person. Any team decisions or notes will be posted in the Discord channel #notes-and-summaries.
- In case of disputes, long-time illness or any other issues please contact a teacher or the student counselor.

## GitHub Workflow
- For source control and Scrum we will use GitHub.
- We are using FEATURE BRANCHES – this means, that every 1 issue, should represent 1 branch, which later gets merged through 1 pull request.
- Each member should push their work to GitHub regularly, preferably after each change, and should not leave work and any big merging issues to stack up, unless it means submitting broken work.
- If a certain problem cannot be resolved by the end of the day, alert the rest of the team to seek help and figure out a solution together.

## Pull Request Workflow

When the work on a branch is ready to be reviewed, you can open a pull request.

1. Have an agreement on public API before making a pull request - API can change after discussion.
  - Reviewer should check if API make sense and is followed.
  - Review should be done by at least one PR, preferably two.
2. Perform a review on your own code first, and check for any conventions not matching and making sure the code is ready to be reviewed.
3. Let the assigned reviewers know that they need to review your PR.
4. Process the comments of the reviewers.
5. Make sure all the CI-CD tests pass.
6. After two approvals, the branch can be merged.

## Code Conventions

| Classes and Structs      | UpperCamelCase  |
|--------------------------|-----------------|
| Enums                    | UpperCamelCase  |
| Template Parameters      | UpperCamelCase  |
| Parameters               | lowerCamelCase  |
| Local Variables          | lowerCamelCase  |
| Global Variables         | UpperCamelCase  |
| Global Functions         | UpperCamelCase  |
| Class and Struct Methods | UpperCamelCase  |
| Class and Struct Fields  | _lowerCamelCase |
| Enum Member              | eUpperCamelCase |
| Global Constants         | ALL_UPPER       |
| Namespaces               | UpperCamelCase  |

## Agreements

 - Ferri de Lange – 210166
 - Luuk Asmus – 224822
 - Leo Hellmig – 220383
 - Rareş Dumitru – 220421
 - Santiago Bernardino – 224229
 - Marcin Zalewski – 220549
 - Lars Janssen – 220015 
 - Lon van Ettinger - 223052