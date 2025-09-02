This page explains the standardized process for moving tickets from the 'In DoR' state to 'Ready' for development.

### Ticket Types Needing DoR Review

- User Stories
- Change Requests

All other ticket types should not require the full DoR review process.


***


### Required Ticket Components - Product Responsibility

- Statement of intent. This can appear as a User Story statement or a Change Request Description.
- DoR Review Checklist. Add the following to the ticket, and add/assign reviewers as applicable to the ticket at the author and team's discretion
```
### DoR Review
- [ ] Analytics Approval (Requirements, Test Scenarios, ACs)
- [ ] Design Approval (Requirements, Test Scenarios, ACs)
- [ ] Developer Approval (Requirements, Test Scenarios, ACs)
- [ ] IA Approval  (Requirements, Test Scenarios, ACs)
- [ ] Assign Testing Responsibilities
  - Analytics, Design, IA, Product, QA
```
- Test Scenarios. The fidelity of these will vary based on the level of solutioning complete prior to development. Examples of this can include: "The tester will make a new Article Page, and will embed the component onto the page to test both the CMS and front-end result", or "Test on all browser options", or "Test at all breakpoints"
- Acceptance Criteria. These are statements that allow for the verification of the requirements of the ticket. A tester should be able to use the combination of the Statement of Intent, the Test Scenarios, and the Acceptance Criteria to evaluate if the feature/update/change is correctly implemented.


***


### Ticket Review Process
1. The Product Owner will ensure that the required information is on the ticket
2. The Product Owner will send a message in a channel that is accessible by the whole team (e.g., Microsoft Teams > NCI-OCPL PS Team > DP General channel)
    1. The message will link to the ticket for DoR Review
    2. The message will give a brief explanation of the ticket
    3. The message will tag the necessary reviewers (One individual from the necessary functional groups will be selected)
    4. The message will indicate when the group review will occur (e.g., "following the completion of tomorrow's standup meeting (Month Day)
3. The tagged individuals from the functional groups will review the ticket between the time the message is sent to the time of meeting to review.
4. The meeting for the review will proceed as follows:
    1. The developer will lead a general summary of what the goal of the ticket will be, and they will add any additional information that they think is important to completing the work.
    2. The developer will ask any clarifying questions they have
        1. Update the ticket with information relating to the answer within the Technical Notes section
    3. The floor will be opened for any questions from any of the reviewers
        1. Update the ticket with information relating to any questions/answers within the Technical Notes section
    4. Reviewers will state their approval or disapproval of the ticket.
    5. If the ticket is approved, move it to the Ready Status.
    6. If the ticket is not approved, return it to the In DoR state, correct/update the ticket, and repeat the process. 