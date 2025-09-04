This page documents the standard template for the checklist for functional groups outside of QA to complete testing to improve the quality and consistency of testing. Note for Product: When adding this to the PR, please also assign Reviewers at the same time.

```
### Ticket and Description

<_Add description here and the ticket that this PR closes below_>

Closes #

### Author Checklist
- [ ] Test Environment URLs (at least the trailing string) have been added to the PR for testing. <_Insert Testing URLs here_>
- [ ] I have reviewed the requirements, test scenarios (YAML), and acceptance criteria defined in the ticket and ensured the work has been completed.

***

- Note: The following steps shall not be initiated until the above steps are complete and the checkboxes are checked.

### Product Reviewer Checklist
- [ ] The solution satisfies all requirements and passes all acceptance criteria
  - [ ] I have reviewed any created or applicable YAML links
  - [ ] I have created and reviewed new, applicable content through the CMS and viewed on the front-end
  - [ ] The solution behaves equivalently in both English and Spanish
  - [ ] The solution behaves equivalently on all browsers (Chrome, FF, and Edge). Note OS System for coverage.
  - [ ] The solution is correct on all breakpoints (Mobile=320px-479px, Mobile Lg=480px-639px, Tablet=640px-879px, Tablet Lg-880px-1023px, Desktop 1024px-1399px, Widescreen>=1400px) and ensure all dimensions match the comp
  - [ ] Keyboard navigation behaves properly and accessibly
  - [ ] Voice over interaction and navigation (cmd + F5 on Mac) behaves properly and accessibly

### Design Reviewer Checklist
- [ ] The solution satisfies all front-end requirements and passes all front-end acceptance criteria
  - [ ] I have reviewed any created or applicable YAML links
  - [ ] I have reviewed content either I or another reviewer created
  - [ ] The front-end display of the solution exactly matches the comp
  - [ ] The solution behaves equivalently in both English and Spanish
  - [ ] The solution behaves equivalently on all browsers (Chrome, FF, and Edge). Note OS System for coverage.
  - [ ] The front-end display of the solution matches the comp at all breakpoints (Mobile=320px-479px, Mobile Lg=480px-639px, Tablet=640px-879px, Tablet Lg-880px-1023px, Desktop 1024px-1399px, Widescreen>=1400px)
  - [ ] The interactive functionality of the solution behaves as expected

### IA Reviewer Checklist
- [ ] The solution satisfies all front-end and CMS requirements and passes all front-end and CMS acceptance criteria
  - [ ] I have reviewed any created or applicable YAML links
  - [ ] I have created and reviewed new, applicable content through the CMS and viewed on the front-end
  - [ ] The solution behaves equivalently in both English and Spanish
  - [ ] The solution behaves equivalently on all browsers (Chrome, FF, and Edge). Note OS System for coverage.
  - [ ] The solution is correct on all breakpoints (Mobile=320px-479px, Mobile Lg=480px-639px, Tablet=640px-879px, Tablet Lg-880px-1023px, Desktop 1024px-1399px, Widescreen>=1400px) and ensure all dimensions match the comp
  - [ ] Keyboard navigation behaves properly and accessibly
  - [ ] Voice over interaction and navigation (cmd + F5 on Mac) behaves properly and accessibly


```