# EARS

## Use Case: 4 - Buy Tickets

### EARS 1
WHILE in idle state, the ticket system SHALL run a checkup of ticket database

### Gherkin 4-2
### EARS 2
WHEN user filled in account info, the authentication system SHALL check for any duplicates in user database

### Gherkin 4-3
### EARS 3
WHEN user is on ticket selection screen, the system SHALL provide graphical view of wagon and seats, route, and schedule on calendar

### Gherkin 4-4, 4-7
### EARS 4
WHEN user is on payment screen, the system SHALL clearly state the items user purchases, and how much to pay in total

### Gherkin 4-5, 4-6
### EARS 5
WHEN bank accepts/rejects request, the email system SHALL notify user on specified email about current ticket state, and deadline for ticket activation (in case of rejection)

### Gherkin 5-0
### EARS 6
WHEN user is on ticket list screen, the system SHALL graphically state information about each ticket individually (wagon + seat, departure-arrival time, route, ticket activation state)