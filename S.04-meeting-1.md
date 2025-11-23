# Sprint 3 Meeting #01 - Sprint Planning

**Date:** 2025-11-17
**Time:** [Duration: 11 hours]
**Location:** Discord Voice Channel
**Scrum Master:** Kevin Ung

## Attendees
- [x] Salvatore Bruzzese
- [x] Souleymane Camara
- [x] Kevin Ung
- [x] Nand Patel
- [x] Dmitrii Cazacu

## Absent
- None

## Agenda
1. Sprint 4 goals and new feature
2. Sprint 4 task assignment
3. Final testing and verification

## Discussion Points

### 1. Pull Request #61 discussion


### 2. Sprint 4 Goals
**Sprint Goal:** Implement a new feature and fix bugs in preparation for the final presentation

**Key Deliverables:**
- US.04: Carpooling and Rental system (Rental system is high priority)
- Bug Fixes: correct bug found during sprint 3 testing
- UI Polish: Consistent styling, mobile responsiveness, loading states
- GitHub: Rework Git documentation to fit standards. 


### 3. User Stories Review
Discussed and prioritized user stories:
- **High Priority:**
  - Task.21: Admin user approval (Foundation for admin features)
  - Task.23: Event moderation backend
  - Task.18/19/20: QR scanner implementation
- **Medium Priority:**
  - Task.22: Organizer approval frontend
  - Task.24: Event moderation frontend
  - Task.25/26: Global analytics dashboard
  - Task.27/28: Organization management
- **Lower Priority:**
  - Task.34/35: Architecture documentation

### 4. Task Assignments

**Backend Team:**
- **Salvatore:** Task.18 (QR scanner integration), Task.19 (QR backend implementation)
- **Dmitrii:** Task.25 (Global stats query), Task.27 (Organizer management backend)
- **Kevin:** Task.21 (Admin approval), Task.23 (Event moderation backend), Task.34 (Backend architecture)

**Frontend Team:**
- **Souleymane:** Task.22 (Organizer approval frontend), Task.26 (Display global stats), Task.28 (Admin management page), Task.35 (Frontend architecture)
- **Nand:** Task.20 (QR upload frontend), Task.24 (Event moderation frontend)

### 5. Technical Decisions

**QR Scanner Approach:**
- Use file upload for QR code images
- Backend will decode and validate QR codes
- Store redemption status in database
- Show recent check-ins on scanner page

**Admin Features:**
- User approval workflow: Pending → Approved/Rejected
- Event moderation: Pending → Approved/Rejected
- Global analytics with real-time statistics
- Organization management with CRUD operations

**UI Polish Strategy:**
- Audit all pages for consistent styling
- Ensure mobile responsiveness
- Add loading states to all forms
- Implement consistent error handling


### 6. Sprint 4 Timeline (4 Weeks)



### 7. Blockers/Issues


## Action Items
- [ ] Research QR code decoding libraries - Salvatore - Due: Oct 23
- [ ] Create admin approval workflow design - Kevin - Due: Oct 23
- [ ] Draft additional feature proposal - Kevin - Due: Oct 25
- [ ] Break down analytics tasks - Dmitrii - Due: Oct 23
- [ ] Start UI audit - Souleymane, Nand - Due: Oct 24
- [ ] Review all Sprint 3 tasks - All - Due: Oct 22

## Next Meeting
- **Date:** 2025-11-19
- **Time:** 19:32
- **Agenda:** Mid-sprint check-in

## Notes
- Team is confident about completing all goals
- Will maintain same velocity as Sprint 3 (depends on how many bugs there are)
- Need to balance feature development with UI polish
- Team agreed to daily async standups continue
- Excited to complete the final sprint!

---

**Meeting Adjourned:** [time not specified]

