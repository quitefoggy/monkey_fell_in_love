Scenario 3-0: Unknown user wants to purchase a ticket
    Given user hasn't created account yet
    When user creates account
    Then system proceeds to ticket selection
    
.# A Scenario that will fail
Scenario 4-1: Unknown user tries to purchase a ticket
    Given user wants to buy a ticket, but has no intention to create an account
    When user tries to book a ticket
    Then system rejects unknown user from further choices
    
Scenario 4-2: user creates an account
    Given user filled in at least email and password, + (currently) optional name, surname, date-of-birth
    When system checks for existing user with email as handle
    Then system creates account with columns (email as login handle, generated email+password hash, name, surname, date-of-birth)
    .# as one of requirements, we do not store passwords in plain, cause duh-uh
    
Scenario 4-3: Known user purchases a ticket
    Given user is logged in, and previously optional info isn't empty (name, surname, and date of birth)
    When user selects route, time, wagon, and place in it, for each ticket they order
    Then system forwards user to payment screen

Scenario 3-1: known user fills in info about themselves
    Given user wants to update/fill-in info
    When user clicks on profile settings menu, inputs information, and clicks confirm
    Then system updates profile info

Scenario 4-4: user pays for their ticket(s)
    Given user already has ticket(s) in shopping cart
    When user filled in card details (card number, CVV key, expiration date) and email (or selects already known email from profile) to send purchase info to
    Then system forwards info to banking system
    .# Banking system is out of our scope for us to cover

Scenario 4-5: banking system accepted payment for ticket(s)
    Given bank approved purchase
    When our system recieves info about success
    Then system creates ticket tied to user's info, and sends ticket info to specified email during purchase

Scenario 4-6: banking system rejects payment
    Given bank disapproved purchase
    When our system recieves info about failure
    Then system notifies user on the specified email during purchase about failure to create tickets, reason why it failed (in this case it's block from bank side), how much purchase costs, and untill when user can repay for ticket to be valid

Scenario 4-7: user re-pays for an unpayed ticket(s) purchase (failed purchase at first)
    Given user knows how much money they need to fully or partially complete purchase
    When user selects purchase to complete, selects same or fills-in a new card info
    Then system forwards info to banking system
    
Scenario 4-8: Known user wants to see their purchased tickets
    Given user is already logged in and has purchases
    When user clicks on specified menu
    Then system returns a list of purchases with their statuses

.# Different case where user hasn't logged in yet
Scenario 5-0: Known user wants to see their purchased tickets
    Given user hasn't logged in, has purchases, but pressed on the specified menu
    When user successfully logs into their account
    Then system returns a list of purchases with their statuses

Scenario 7-0: Known worker decides to post some news
    Given worker is logged in
    When worker filled in the text and presses a button to post
    Then system records which user, when, and where the user posted some news

.# Same goes for the schedule update/expansion
Scenario 6-0: Known worker updates/expands schedule
    Given worker is logged in, and has correctly planned schedule
    When worker filled in new schedule record and presses the post button
    Then system updates schedule database and notifies redistribution sub-systems of change

.# We DO NOT take into account cases where worker hasn't logged in yet, as only logged-in users which are workers can get to that menu
