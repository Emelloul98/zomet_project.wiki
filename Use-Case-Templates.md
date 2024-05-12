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


# Burn the table into the chip

**Name:** Burn table into chip

**Brief Description:** The user clicks on the burn button and the table is delivered to the chip 

**Primary actors:**
- User.

**Secondary actors:**
- Chip.

**Preconditions:**
1. Log-in is completed.
2. A clock is selected.
3. A circuit breaker is chosen.
4. The current table is displayed on the screen.
5. The table has been edited.

**Basic Flow:**
1. The user clicks the "Download" button.
2. The system transfers the table to the chip via Bluetooth.
3. The chip sends a confirmation message to the app.
4. The system displays the confirmation message on the screen.

**Alternative flow:**
- None.

**Exception Flows:**
1. Bluetooth error occurs during the transfer of the table to the chip or when receiving the confirmation message from the chip.

**Post Conditions:**
1. The table is successfully burned onto the chip.
2. The confirmation message is displayed on the screen.
3. The clock operates according to the hours defined in the table.