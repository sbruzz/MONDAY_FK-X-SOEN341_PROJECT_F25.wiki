# Sprint 2 Contribution Log
**Name:** Nand Patel
**Student ID:** 40294756
**GitHub Username:** ns-1456
**Role:** Frontend Developer

## Week 1 (Sept 30 - Oct 6, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Oct 1 | Team meeting | Sprint 2 planning and task assignment | 2 hours | - |
| Oct 2 | Research | Researched session management in Razor Pages | 2 hours | Task.32, US.03 |
| Oct 3 | Frontend development | Started session-based home page routing | 3 hours | Task.32, US.03 |
| Oct 4 | Page models | Implemented role-based redirects in PageModels | 4 hours | Task.32, US.03 |
| Oct 5 | Testing | Tested session handling for different roles | 2 hours | Task.32, US.03 |

**Total Time This Week:** 13 hours

---

## Week 2 (Oct 7 - Oct 13, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Oct 8 | Team meeting | Mid-sprint check-in | 1.5 hours | - |
| Oct 9 | Frontend development | Created role-specific layouts | 5 hours | Task.32, US.03 |
| Oct 10 | Session handling | Implemented session checks on all protected pages | 4 hours | Task.32, US.03 |
| Oct 11 | Bug fixing | Fixed session timeout redirect issues | 2.5 hours | Task.32, US.03 |
| Oct 12 | Testing | Tested session persistence across pages | 2 hours | Task.32, US.03 |
| Oct 13 | Code review | Reviewed login backend implementation | 1 hour | Task.30 |

**Total Time This Week:** 16 hours

---

## Week 3 (Oct 14 - Oct 20, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Oct 15 | Team meeting | Sprint 2 review and retrospective | 2 hours | - |
| Oct 16 | Frontend development | Improved login page UI and functionality | 2 hours | Task.31, US.04 |
| Oct 17 | Frontend development | Enhanced login form validation | 2.5 hours | Task.31, US.04 |
| Oct 18 | Testing | Comprehensive testing of authentication flows | 3 hours | Task.31, US.04 |
| Oct 19 | Bug fixing | Fixed edge cases in session management | 2 hours | Task.32, US.03 |
| Oct 20 | Documentation | Documented session handling patterns | 1.5 hours | - |

**Total Time This Week:** 13 hours

---

## Summary

### Key Contributions
- **US.03: Session-Based Authentication and Role-Based Routing** [3 points] [Status: Done]
  - Implemented complete session-based authentication system and role-based routing
  - Created session validation middleware, automatic redirects based on user roles
  - Implemented role-specific home page routing (Student/Organizer/Admin)
  - Ensured session persistence across page reloads
  - Created helper methods in base page models to simplify session checks across all protected pages

- **US.04: Login Functionality** [2 points] [Status: Done]
  - Enhanced login page UI and functionality
  - Implemented comprehensive form validation
  - Improved user experience with better error messages and loading states
  - Integrated login page with session-based authentication system

- **Task.31 - [Frontend] Login page** [2 points] [Status: Done]
  - Enhanced login page UI and functionality
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/31

- **Task.32 - [Frontend] Session-based home pages** [3 points] [Status: Done]
  - Implemented session-based authentication and role-based routing
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/32

### Tasks Completed
- US.03: Session-Based Authentication and Role-Based Routing [3 points]
- US.04: Login Functionality [2 points]
- Task.31 - [Frontend] Login page [2 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/31
- Task.32 - [Frontend] Session-based home pages [3 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/32

### Challenges Faced
- **Challenge:** Session data not persisting across page reloads in some browsers
  - **Resolution:** Configured session cookies with proper HttpOnly and SameSite policies

- **Challenge:** Circular redirects when sessions expired
  - **Resolution:** Added proper return URL handling to avoid redirect loops

- **Challenge:** Role-based routing logic becoming complex
  - **Resolution:** Refactored complex role-based routing logic into helper methods

- **Challenge:** Ensuring login errors were displayed clearly without revealing security-sensitive information
  - **Resolution:** Implemented proper loading states during authentication to provide user feedback

### Learnings
- Mastered ASP.NET Core session management
- Learned about cookie security best practices (HttpOnly, Secure, SameSite)
- Improved understanding of the difference between authentication and authorization
- Learned state management patterns in server-side applications
- Enhanced debugging skills for browser storage issues
- Learned about security best practices in authentication UI, particularly around error message handling
- Gained experience in creating user-friendly authentication flows
- Learned the importance of providing clear feedback during authentication processes

### Story Points Summary
- **Total Story Points:** 5 points (3 + 2)
- **Completed:** 5 points
- **Completion Rate:** 100%

---

**Total Time Spent on Sprint 2:** 42 hours
