# Sprint 1 Contribution Log
**Name:** Nand Patel
**Student ID:** 40294756
**GitHub Username:** ns-1456
**Role:** Frontend Developer

## Week 1 (Sept 9 - Sept 15, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Sept 9 | Team meeting | Sprint 1 kickoff and planning | 2 hours | - |
| Sept 10 | Environment setup | Installed .NET 9.0 SDK and development tools | 2 hours | - |
| Sept 11 | Repository setup | Cloned repo and explored Razor Pages structure | 2 hours | - |
| Sept 12 | Frontend development | Created SignupStudent.cshtml page | 3.5 hours | Task.19, US.01 |
| Sept 13 | Frontend development | Created SignupOrganizer.cshtml page | 3.5 hours | Task.19, US.02 |
| Sept 14 | UI design | Designed signup form layouts with validation | 2 hours | Task.19 |

**Total Time This Week:** 15 hours

---

## Week 2 (Sept 16 - Sept 22, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Sept 16 | Team meeting | Mid-sprint check-in | 1.5 hours | - |
| Sept 17 | Form validation | Added client-side and server-side validation | 4 hours | Task.19, US.01 |
| Sept 18 | Backend development | Created student table and database model | 3 hours | Task.04, US.01 |
| Sept 19 | Form handling | Integrated signup forms with backend | 3 hours | Task.19, US.01, US.02 |
| Sept 20 | CSS styling | Styled signup pages with brand colors | 2.5 hours | Task.19 |
| Sept 21 | Testing | Tested signup flows for all user types | 2 hours | Task.19 |

**Total Time This Week:** 16 hours

---

## Week 3 (Sept 23 - Sept 29, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Sept 24 | Team meeting | Sprint 1 review and retrospective | 2 hours | - |
| Sept 25 | Backend development | Completed student table creation and relationships | 2 hours | Task.04, US.01 |
| Sept 26 | Form validation | Fixed password confirmation validation | 2.5 hours | Task.19, US.01 |
| Sept 27 | Bug fixing | Fixed organization dropdown population issue | 2.5 hours | Task.19, US.02 |
| Sept 28 | Testing | Cross-browser testing of signup forms | 2 hours | Task.19 |
| Sept 29 | Documentation | Documented signup page structure and validation | 1.5 hours | - |

**Total Time This Week:** 12.5 hours

---

## Summary

### Key Contributions
- **US.01: Student Signup and Registration** [5 points] [Status: Done]
  - Primary developer for the student signup page
  - Implemented complete signup form with comprehensive validation
  - Used both client-side JavaScript and server-side Razor validation tag helpers
  - Worked on backend student table creation, ensuring proper data modeling and database relationships
  - Implemented form handling, model binding, and error display integration
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/4

- **US.02: Organizer Signup and Registration** [3 points] [Status: Done]
  - Implemented organizer signup page with organization selection functionality
  - Created dropdown that dynamically loads organizations from the database
  - Implemented form validation specific to organizer requirements
  - Ensured proper integration with backend authentication system
  - Styled page to match student signup page for consistency

- **Task.04 - [Backend] Creation of the student table** [2 points] [Status: Done]
  - Created student table with proper database relationships
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/4

- **Task.19 - [Frontend] Implement signup pages (Student and Organizer)** [3 points] [Status: Done]
  - Implemented both student and organizer signup pages
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/19

### Tasks Completed
- US.01: Student Signup and Registration [5 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/4
- US.02: Organizer Signup and Registration [3 points]
- Task.04 - [Backend] Creation of the student table [2 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/4
- Task.19 - [Frontend] Implement signup pages (Student and Organizer) [3 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/19

### Challenges Faced
- **Challenge:** Form validation not displaying errors properly
  - **Resolution:** Used Razor validation tag helpers and jQuery validation library integration for proper error display

- **Challenge:** Password confirmation validation not working
  - **Resolution:** Implemented custom Compare validation attribute for matching passwords

- **Challenge:** Organization dropdown not populating correctly
  - **Resolution:** Fixed PageModel to load organizations in OnGetAsync method, debugging the data loading logic

- **Challenge:** Form validation that displayed errors correctly
  - **Resolution:** Learned Razor validation tag helpers and jQuery validation library integration

### Learnings
- Mastered ASP.NET Core form handling and model binding
- Learned how to properly use data annotations for validation
- Improved understanding of client-side versus server-side validation
- Gained experience with Razor validation tag helpers and custom validation attributes in C#
- Enhanced skills in jQuery validation library
- Learned about dynamic data loading in Razor Pages
- Gained experience in creating consistent UI patterns across different pages while maintaining unique functionality for each user type
- Learned the importance of proper data binding and async/await patterns in ASP.NET Core

### Story Points Summary
- **Total Story Points:** 8 points (5 + 3)
- **Completed:** 8 points
- **Completion Rate:** 100%

---

**Total Time Spent on Sprint 1:** 43.5 hours
