# Group Project: Team Agreement

## Planning Meeting
**Members:** Steph, Ekow, Latherio, Negin

## Date: 3.10.24

**9:30 am PST - 6:00 pm PST**

**Project Ideas:**
-PredictoCrypto - 

## Project Management Tool
- Invision

## WhiteBoard Tool
- [Figma]

## GitFlow

### Our Branch Structure:

**Safeguards:**
- Minimum branch approval required (three approvals before merging).
- Lock the main branch.
- Create a dev branch as the development "main" branch.
- Pull before you push.

### Flow:
- Every team member is assigned a feature.
- Push the feature to your branch and merge it to the dev branch.
- Approval process for merging.
- After MVP, two people merge dev into main.
- Restore the true main branch.

### Model Considerations:
**Branch Structure:**
- Main Branch Locking: Good practice for stability.
- Dev Branch: Development branch for ongoing work.

**Safeguards:**
- Branch Approval: Require approvals for code quality.

**Workflow:**
- Feature Branches: Isolate changes until ready for merge.
- Merge to Dev Branch: Standard practice for integration.
- MVP Integration: Designate individuals for merging after MVP.
- Restoring Main Branch: Maintain a clean and stable main branch history.

**Considerations:**
- Testing: Ensure proper testing procedures.
- Documentation: Clearly document the workflow.
- Communication: Clear communication, especially during MVP integration.

## Deliverable
Start a public-facing GitHub markdown file and include the following components in your team agreement submission.

### Cooperation Plan

#### Key Strengths:
- **Steph:**
  - *Strengths:* Executive assistant capabilities, COO growth potential.
  - *Utilization:* Organizing and streamlining project management, strategic planning.

- **Ekow:**
  - *Strengths:* Leader, logical and problem-solving oriented, persistent.
  - *Utilization:* Effective team guidance, problem-solving, persistent task completion.

- **Negin:**
  - *Strengths:* Silent threat, problem-solving, attention to detail, passionate.
  - *Utilization:* Detailed problem-solving, passion for motivation, attention to detail for high-quality deliverables.

- **Kidd:**
  - *Strengths:* Technically inclined, optimistic, well-spoken.
  - *Utilization:* Technical expertise for complex challenges, optimism for morale, effective communication.

#### Professional Competencies:
**Areas for Development:**
- **Steph:** Strategic leadership and decision-making.
- **Ekow:** Effective communication and delegation.
- **Negin:** Time management and assertiveness.
- **Kidd:** Project documentation and knowledge sharing.

#### Approach to Day-to-Day Work:
**Collaborative Understanding:**
- Regular team meetings for understanding project aspects.
- Cross-functional training sessions for knowledge sharing.
- Rotate responsibilities for exposure to various project facets.

**Task Delegation:**
- Assign tasks based on strengths and development goals.
- Encourage open communication for clarifications and assistance.
- Regularly reassess workload distribution for balance.

**Continuous Improvement:**
- Foster continuous learning and improvement.
- Regular feedback sessions for challenges and growth opportunities.
- Encourage mentorship within the team for skill enhancement.

### Conflict Plan
Describe at least:
- What will be your group’s process to resolve conflict when it arises?
- What will your team do if one person is taking over the project and not letting others contribute?
- How will you approach each other and the challenges of the project, considering varied understanding and skill levels?
- How will you raise concerns about members not adequately contributing?
- How and when will you escalate the conflict if resolution attempts are unsuccessful?

**Open Communication:**
- Encourage open expression of concerns during regular team meetings.
- Establish dedicated time for conflict resolution discussions.

**Mediation and Facilitation:**
- Designate a neutral mediator within the team.
- Schedule periodic check-ins for ongoing conflict resolution.

**Rotational Leadership:**
- Implement a rotational leadership model.
- Set guidelines for transitions and collaborative decision-making.

**Skill Enhancement Initiatives:**
- Organize skill-sharing sessions and workshops.
- Establish mentorship pairs for knowledge exchange.

**Transparent Expectations:**
- Clearly define roles and responsibilities.
- Regularly revisit expectations for acknowledgment.

**Constructive Feedback:**
- Foster a culture of constructive feedback.
- Encourage positive reinforcement and acknowledgment.

**Timely Conflict Resolution:**
- Set a timeframe for addressing conflicts.
- Establish a protocol for reporting and prompt resolution.

**Concerns about Dominance:**
- Encourage raising concerns during team meetings.
- Facilitate discussions on collaboration importance.

**Addressing Varied Skill Levels:**
- Promote a collaborative learning environment.
- Utilize mentorship pairs for skill development.

**Raising Concerns about Contributions:**
- Establish a respectful feedback process.
- Encourage direct communication for collaborative solutions.

**Escalation Process:**
- Define a clear escalation path.
- Involve higher management or HR if internal attempts fail.
- Timely intervention for external mediation if necessary.

**Continuous Improvement:**
- Regularly review and refine the conflict resolution plan.
- Implement improvements based on feedback and experiences.

### Communication Plan
Before beginning the project, determine how your group will communicate.

Describe at least:
- What hours will you be available to communicate?
- What platforms will you use to communicate (Slack, phone, etc.)?
- How often will you take breaks?
- What is your plan if you start to fall behind?
- How will you communicate after hours and on the weekend?
- What is your strategy for ensuring everyone’s voice is heard?
- How will you ensure a safe environment for everyone to speak up?

**Communication Hours:**
- Steph: 11am-1am EST
- Kidd: 11am-1am EST
- Negin: 9am - 6pm PST
- Ekow: 12pm - 9pm EST

**Communication Platforms:**
- Slack
- Remo
- Agreed upon alternative

**Breaks:**
- Each adult determines appropriate break times, respecting individual needs.

**Falling Behind:**
- Reconvene and adjust work schedule or workflow.

**After Hours and Weekends:**
- Slack
- Remo
- Agreed upon alternative

**Ensuring Everyone’s Voice is Heard:**
- Mindful communication.
- Everyone has an opportunity to be heard as a team member.

**Safe Environment:**
- Compliment sandwich approach.
  
## Work Plan

**Identifying, Assigning, and Completing Tasks:**
- Utilize a project management tool.
- Explicitly call out work hours and task distribution.
  
**Project Management Tool:**
- [Link to Project Management Tool]

## Presentation Deck
- [Link to Presentation Deck](https://docs.google.com/presentation/d/1qtk-lBF2fSDQ6VZPyW7gcigbV21u-4x-UEj0RwBaDp0/edit?usp=sharing)

**Schedule for Practice Session:**
- Work with the instructor to schedule a practice run during the class session before the actual presentation.

## Submitting Your Work
- Group submission; only one person must submit for group credit.
- Include everyone's names at the top of the document.
- Submit a link to the GitHub markdown file for the Team Agreement.
- Notify the instructor when ready for review.

### Advice on GitFlow from Kim Damalas

### Structure
- One main branch locked down, requiring 2 people to push.
- One development branch (dev) with the same restriction.
- Multiple feature branches for individual or paired work.

### Workflow
1. Developers use feature branches for daily coding with several commits.
2. After code review by the team, push feature(s) to the dev branch (ideally daily).
3. Leave dev to collect all project code until the code base is locked by the team.
4. Push dev to main at the time of production release (before or after presentation but before Canvas submission).

### Daily Routine
- Before starting any work, perform a `git pull origin main` to the local machine.
- Create a new branch (`git checkout -b <branch feature name>`) to ensure the latest code base.

### Best Practices
- Always build feature branches off main.
- In Pull Requests (PRs), avoid choosing the option to delete feature branches.
- You might need to go back to them to fix something and re-push.

### Testing
- Create a testing feature branch for early testing or a standalone testing branch as a copy of dev.
- Testing branch README should have a description of additions after testing, as it effectively locks the code for testing.
- Ensure that the code is fully capable with all main features done before creating the top-level testing branch.

### Additional Notes
- Avoid copying over too early; ensure the code is close to completion before creating testing branches.
- Testing can occur simultaneously with other development tasks.
- Committing to a feature branch means the code is saved and recoverable, even if you don't push to dev.

