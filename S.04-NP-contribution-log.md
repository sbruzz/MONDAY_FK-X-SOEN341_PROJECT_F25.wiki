# Sprint 4 Contribution Log

**Name:** Nand Patel

**Student ID:** 40294756

**GitHub Username:** ns-1456

**Role:** Frontend Developer / Backend Developer

## Week 1 (Nov 11 - Nov 17, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Nov 11 | Team meeting | Sprint 4 planning and task assignment | 2 hours | - |
| Nov 12 | Research | Researched geocoding APIs and distance calculation | 3 hours | Task.37, US.07 |
| Nov 13 | Backend development | Implemented MapService for geocoding | 4 hours | Task.37, US.07 |
| Nov 14 | Backend development | Implemented Haversine formula for distance calculation | 3 hours | Task.37, US.07 |
| Nov 15 | Backend development | Created CarpoolSuggestionService | 4 hours | Task.36, Task.37, US.07 |
| Nov 16 | Testing | Unit tests for MapService | 2.5 hours | Task.37, US.07 |
| Nov 17 | Testing | Integration tests for carpool services | 2.5 hours | Task.36, US.07 |

**Total Time This Week:** 21 hours

---

## Week 2 (Nov 18 - Nov 24, 2025)

### Activities

| Date | Activity | Description | Time Spent | Related Issue/Task |
|------|----------|-------------|------------|-------------------|
| Nov 18 | Team meeting | Mid-sprint check-in | 1.5 hours | - |
| Nov 19 | Backend development | Enhanced carpool matching algorithm | 3.5 hours | Task.36, US.07 |
| Nov 20 | Utility classes | Created additional helper classes (QueryHelper, ValidationHelper) | 4 hours | - |
| Nov 21 | Testing | Comprehensive testing suite for services | 3.5 hours | Task.36, Task.37, US.07 |
| Nov 22 | Documentation | Documented MapService and CarpoolSuggestionService | 2.5 hours | Task.37, US.07 |
| Nov 23 | Code review | Reviewed carpool system implementation | 2 hours | Task.36, US.07 |
| Nov 24 | Bug fixing | Fixed rate limiting issues with OpenStreetMap API | 2 hours | Task.37, US.07 |

**Total Time This Week:** 19 hours

---

## Summary

### Key Contributions
- **US.07: Carpool System and Room Rentals** [5 points] [Status: Done]
  - Implemented significant portions of the carpool system backend
  - Created MapService for geocoding addresses and calculating distances
  - Developed CarpoolSuggestionService for proximity-based carpool matching
  - Created comprehensive unit and integration tests for these services
  - Developed utility helper classes that supported the carpool system implementation
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/46

- **Task.36 - [Backend] Carpool system implementation** [2 points] [Status: Done]
  - Implemented carpool system backend
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/36

- **Task.37 - [Backend] Map integration for carpool suggestions** [3 points] [Status: Done]
  - Implemented MapService with OpenStreetMap Nominatim API integration
  - Implemented distance calculation using Haversine formula
  - Created proximity-based carpool matching system
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/48

- **Utility Classes Development** [8 points] [Status: Done]
  - Created 15+ utility helper classes including:
    - Constants, ValidationHelper, DateTimeHelper, StringExtensions
    - ErrorHandler, QueryHelper, PasswordHelper, EmailHelper
    - FormatHelper, ServiceExtensions, CacheHelper, LoggingHelper
    - ResponseHelper, FileHelper, NumberHelper
  - These classes are used throughout the application

- **Comprehensive Testing Suite** [5 points] [Status: Done]
  - Unit tests for services (CarpoolService, RoomRentalService, ProximityService, MapService)
  - Integration tests for services with database interactions
  - Test helper classes (InMemoryDbContextFactory, IntegrationTestDbContextFactory)
  - Boundary testing and equivalence partitioning for thorough test coverage

- **Task.45: Architecture Improvement** [2 points] [Status: Done]
  - Contributed to architecture improvements
  - GitHub Issue: https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/62

### Tasks Completed
- US.07: Carpool System and Room Rentals [5 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/46
- Task.36 - [Backend] Carpool system implementation [2 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/36
- Task.37 - [Backend] Map integration for carpool suggestions [3 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/48
- Utility Classes Development [8 points]
- Comprehensive Testing Suite [5 points]
- Task.45: Architecture Improvement [2 points] - https://github.com/sbruzz/MONDAY_FK-X-SOEN341_PROJECT_F25/issues/62

### Challenges Faced
- **Challenge:** Integrating with OpenStreetMap Nominatim API while respecting rate limiting requirements
  - **Resolution:** Implemented proper rate limiting and caching mechanisms

- **Challenge:** Implementing Haversine formula correctly for distance calculations
  - **Resolution:** Studied spherical geometry and implemented accurate distance calculation algorithm

- **Challenge:** Ensuring accurate proximity matching
  - **Resolution:** Created comprehensive tests and refined matching algorithm

- **Challenge:** Creating comprehensive tests for services that depend on external APIs
  - **Resolution:** Used careful mocking and test design with test helper classes

### Learnings
- Learned about geocoding APIs and how to work with external services while respecting their usage policies
- Mastered the Haversine formula for distance calculations
- Learned about proximity-based matching algorithms
- Enhanced testing skills for services with external dependencies
- Learned about rate limiting and API integration best practices
- Learned how to design reusable utility classes that follow SOLID principles
- Learned the importance of comprehensive documentation (XML comments) for maintainability
- Learned how to create extension methods that enhance existing types
- Learned best practices for error handling and logging in a centralized manner
- Learned how to structure helper classes for maximum reusability
- Learned how to write effective unit tests using xUnit and FluentAssertions
- Learned how to create integration tests that test real database interactions
- Learned the importance of test helpers and factories for reducing test code duplication
- Learned how to use in-memory databases for fast unit testing
- Learned best practices for test organization and naming conventions

### Story Points Summary
- **Total Story Points:** 25 points (5 + 2 + 3 + 8 + 5 + 2)
- **Completed:** 25 points
- **Completion Rate:** 100%

---

**Total Time Spent on Sprint 4:** 40 hours

