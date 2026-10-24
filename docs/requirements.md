# Requirements

## Functional requirements (FR)
- **FR1:** The system shall allow students to search, filter, and view details for all active campus events by category, date, and venue.
- **FR2:** The system shall automatically pre-fill student profile details (Name, Student ID, Email) during event registration and prevent duplicate registrations for the same event.
- **FR3:** The system shall generate a unique QR code ticket upon successful registration and send a confirmation email to the student's registered email address.
- **FR4:** The system shall manage event capacity in real time by transitioning registration to a waitlist system when capacity is reached and automatically notifying waitlisted users when a spot opens up.
- **FR5:** The system shall provide event organizers with a dashboard to monitor registration statistics, export participant list (CSV/Excel), and scan QR codes at venue entrances to mark attendance.

## Non-functional requirements (NFR)
- **NFR1 (Performance):** The system shall process and send registration confirmation emails with generated QR code tickets within 5 seconds of form submission.
- **NFR2 (Scalability):** The system shall support a minimum of 500 concurrent active users during peak registration windows without degraded performance or server downtime.
- **NFR3 (Reliability):** The system shall ensure 99.5% uptime during standard academic semester operating periods.
