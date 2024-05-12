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

# Change verifications

**Name:** Change verifications

**Brief Description:** This use case involves the user changing clock verifications in the clock control system. The user is only allowed to change the clock's name and password.

**Actors:**
1. User.

**Preconditions:**
1. Log in.
2. Clock choose.
3. The clock must be connected and operational.
4. Electrical products must be configured to respond to clock verifications.

**Basic Flow:**
1. User selects the option to change verifications in the clock control system.
2. System presents a list of existing verifications for the user to choose from.
3. The user will change the clocks name or password. 
4. The system validates the new name and password for correctness and security requirements.
5. If the new name and password meet the validation criteria, the system saves the changes.
6. Updating the cloud-based list of clocks with the recent changes.
7. The system notifies the user that the clock's name and/or password has been successfully updated.

**Alternative flow:**
1. The user can select a default name suggested by the system. 

**Exception Flows:**
1. The clock is not connected or operational.
2. Any validation errors with the new name or password, such as insufficient complexity or conflicts.

**Post Conditions:**
1. The clock's name and/or password are updated in the clock control system.
2. User can connect to the clock using the new password.
3. The new clock is updated in the cloud server's list of clocks.

# Use Case Template

**Name:** Choose clock

**Brief Description:** This use case describes the process of selecting a clock from the user's private clocks list that is displayed on the screen to perform actions such as setting schedules, adjusting settings, or viewing details.

**Primary actors:**
- User.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. The application is installed and running on the user's device.
2. The user is logged into the system.
3. The user has a private list of connected clocks.
4. The private list of connected clocks is displayed on the screen.

**Basic Flow:**
1. The user scrolls through the list to find and select a specific clock.
2. The system verifies the selected clock's availability and connectivity.
3. System displays the selected clock's details and options for manipulation.
4. On the screen that will appear, the user will have the option to delete the clock from the list.
5. The user gains access to manipulate the clock based on the displayed options and details.

**Alternative flow:**
1. The user enters the name or identifier of the clock into a search bar provided by the system.

**Exception Flows:**
1. A communication error with the selected clock.

**Post Conditions:**
1. The system successfully verifies the selected clock's availability and connectivity to ensure it can be manipulated.
2. The manipulation page of the clock, displaying its details and options for further manipulation, remains displayed for the user's convenience after completing the interaction.
3. If the user chooses to delete the clock from the list during the interaction, the clock is removed from their private list of connected clocks upon confirmation.

# Choose clock

**Name:** Choose clock

**Brief Description:** This use case describes the process of selecting a clock from the user's private clocks list that is displayed on the screen to perform actions such as setting schedules, adjusting settings, or viewing details.

**Primary actors:**
- User.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. The application is installed and running on the user's device.
2. The user is logged into the system.
3. The user has a private list of connected clocks.
4. The private list of connected clocks is displayed on the screen.

**Basic Flow:**
1. User scrolls through the list to find and select a specific clock.
2. System verifies the selected clock's availability and connectivity.
3. System displays the selected clock's details and options for manipulation.
4. On the screen that will appear, the user will have the option to delete the clock from the list.
5. User gains access to manipulate the clock based on the displayed options and details.

**Alternative flow:**
1. User enters the name or identifier of the clock into a search bar provided by the system.

**Exception Flows:**
1. A communication error with the selected clock.

**Post Conditions:**
1. The system successfully verifies the selected clock's availability and connectivity to ensure it can be manipulated.
2. The manipulation page of the clock, displaying its details and options for further manipulation, remains displayed for the user's convenience after completing the interaction.
3. If the user chooses to delete the clock from the list during the interaction, the clock is removed from their private list of connected clocks upon confirmation.

