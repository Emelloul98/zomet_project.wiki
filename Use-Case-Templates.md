# Add clock to list

**Name:** Add clock to list.

**Brief Description:** This use case describes the process of adding a clock to the user connected clocks list.

**Primary actors:**
- User.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. The user has logged into the application and has appropriate permissions to add clocks.
2. The user has identified the clock they want to add to the list.

**Basic Flow:**
1. The user selects a clock from the displayed list.
2. User enters a validation key associated with the clock to verify its authenticity.
3. The system adds the selected clock to the list that is related to the user in the server DB.
4. The application confirms the successful addition of the clock.
5. The application retrieves the connected clock list of the user from the server DB.

**Alternative flow:**
- None.

**Exception Flows:**
1. Invalid validation key for the clock.
2. Internal DB server error.

**Post Conditions:**
1. The clock is included in the user's list of connected clocks in the cloud server.
2. The user receives a confirmation message on the screen.