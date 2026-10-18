# User Stories

1. **Browse Upcomimg Campus Event (FR1)**
**User Story:** As a student, I want to browse a list of upcoming campus events with filters for category, date, and venue, so that I can quickly find events that interest me and fit my schedule. 
    **Acceptance criteria:**
    - The event catalog must display all active upcoming events with essential details.
    - The user must be able to filter events by category and filter by date range.
2. **Event Registration (FR2)**
**User Story:** As a student, I want to register for an event using my student account, so that my attendance spot is reserved without having to re-enter my personal details. 
    **Acceptance criteria:**
    - When logged in, clicking "Register" must automatically pre-fill student details and successfully submit the registration upon confirmation.
    - The system must prevent duplicate registration by displaying a message if the student has already registered for the same event.
3. **Instant Event Check-in via QR Scan (FR5)**
**User Story:** As an event organizer, I want to scan students' QR code tickets at the event entrance using a mobile device, so that attendance can be validated and marked instantly. 
    **Acceptance criteria:**
    - Scanning a valid student QR code must display a green success notification with the student's details and instantly update their attendance status to "Attended".
    - Scanning an invalid or already-scanned QR code must display an alert message preventing duplicate check-ins. 