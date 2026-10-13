# User Stories

1. As a student, I want to browse a list of upcoming campus events with filters for category, date, and venue, so that I can quickly find events that interest me and fit my schedule. (FR1)
    Acceptance criteria:
    - The event catalog must display all active upcoming events with essential details.
    - The user must be able to filter events by category and filter by date range.
2. As a student, I want to register for an event using my student account, so that my attendace spot is reserved without having to re-enter my personal details. (FR2)
    Acceptance criteria:
    - When logged in, clicking "Register" must automatically pre-fill student details and successfully submit the registration upon confirmation.
    - The system must prevent duplicate registration by displaying a message if the student has already registered for the same event.
3. As an event organizer, I want to scan students' QR code tickets at the event entrance using a mobile device, so that attendance can be validated and marked instantly. (FR3)
    Acceptance criteria:
    - Scanning a valid student QR code must display a green success notification with the student's details and instantly update their attendance status to "Attended".
    - Scanning an invalid or already-scanned QR code must display an alert message preventing duplicate check-ins. 