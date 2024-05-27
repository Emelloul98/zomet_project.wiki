# Add clock to list

**Name:** Add clock to list.

**Brief Description:** This use case describes the process of adding a clock to the user-connected clocks list.

**Primary actors:**
- User.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. The user has logged into the application and has appropriate permissions to add clocks.
2. The user has identified the clock they want to add to the list.

**Basic Flow:**
1. The user selects a clock from the displayed list.
2. The user enters a validation key associated with the clock to verify its authenticity.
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
2. The user can connect to the clock using the new password.
3. The new clock is updated in the cloud server's list of clocks.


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
5. The user gains access to manipulate the clock based on the displayed options and details.

**Alternative flow:**
1. The user enters the name or identifier of the clock into a search bar provided by the system.

**Exception Flows:**
1. A communication error with the selected clock.

**Post Conditions:**
1. The system successfully verifies the selected clock's availability and connectivity to ensure it can be manipulated.
2. The manipulation page of the clock, displaying its details and options for further manipulation, remains displayed for the user's convenience after completing the interaction.
3. If the user chooses to delete the clock from the list during the interaction, the clock is removed from their private list of connected clocks upon confirmation.

# Circuit breaker selection

**Name:** Circuit breaker selection

**Brief Description:** The user chooses which circuit breaker he wants to select from the current clock, each clock has two circuit breakers.

**Actors:**
1. User.

**Preconditions:**
1. The user must log in to the system.
2. Access the list of clocks.
3. Choose a clock from the list.

**Basic Flow:**
1. Users input the serial number of the circuit breaker they want to use.
2. The system searches for the matching circuit breaker in the cloud.
3. The system loads the current table of the selected circuit breaker.
4. Users can decide what action to take with the loaded table.

**Alternative flow:**
1. Users can choose a circuit breaker from a scroll box instead of entering a serial number.

**Exception Flows:**
1. Incorrect serial number entered.
2. Poor Internet connection can result in an unsuccessful load from the cloud.

**Post Conditions:**
1. The table of the chosen circuit breaker is displayed on the screen.

# Edit table

**Name:** Edit table

**Brief Description:** The user can set the clock to the hours and days when he wants to turn on the electrical device.

**Primary actors:**
- User.

**Secondary actors:**
- Device file system.

**Preconditions:**
1. Login is completed.
2. A clock is selected.
3. A circuit breaker is chosen.
4. The current table is displayed on the screen.

**Basic Flow:**
1. Users can add or delete a row in the table.
2. They select a row in the table for editing.
3. Users choose the frequency of clock activation.
4. They select a day.
5. Users edit the switch-on and switch-off times.
6. Users decide whether to save the edited table in their device's local file system.

**Alternative flow:**
1. Users can load a previously saved table instead of editing a new one.
2. Users have the option to choose activation times from sunrise to sunset instead of specific hours.

**Exception Flows:**
1. The switch-on time is later than the switch-off time.
2. There is a connection error to the device's file system.

**Post Conditions:**
1. All time fields in the table rows are filled.




# Show connected clocks list
**Name:** Show connected clocks list

**Brief Description:** This use case describes the process of displaying the user's private list of connected clocks in the system.

**Primary actors:**
- User.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. The user has logged into the application and has appropriate permissions to view their connected clocks list.

**Basic Flow:**
1. User selects the option to view their list of connected clocks.
2. The system retrieves the user's private list of connected clocks from the cloud server.
3. The application displays the list of connected clocks to the user.

**Alternative flow:**
- None

**Exception Flows:**
1. Internal cloud server error.

**Post Conditions:**
1. The user can view their private list of connected clocks in the application.



# Search for clocks
**Name:** Search for clocks

**Brief Description:** This use case describes the process of searching for existing clocks in the area, like searching for Wi-Fi networks.

**Primary actors:** 
- User.

**Secondary actors:** 
- Cloud server.

**Preconditions:**
1. The application is installed and running on the user's device.
2. The device has a functional network connection.

**Basic Flow:**
1. User clicks on the search button.
2. The application initiates a search for nearby clocks.
3. The system retrieves a list of available clocks in the area.
4. The application displays the list of available clocks to the user.
5. User selects a clock from the list to view details or interact with it.

**Alternative flow:**
1. User manually provides the unique identifier or name of the known clock in the search bar.

**Exception Flows:**
1. Network or location service issues during the search.
2. Internal chip error.

**Post Conditions:**
1. A list of the available clocks in the area is shown, the user can view the details and interact with them.




# Save table
**Name:** Save table 

**Brief Description:** This use case involves saving a table in the local file system for future reference or editing.

**Actors:** 
- User

**Preconditions:**
1. Login is completed.
2. A clock is selected.
3. A circuit breaker is chosen.
4. The current table is displayed on the screen.
5. Changes have been made to the current table.

**Basic Flow:**
1. User selects the option to save the table.
2. The system validates the table for correctness and format.
3. If validation is successful, the system provides the option for the user to extract the saved table as a file.
4. User enters a name for the file.
5. The system saves the table as a file with the specified name on the user's device.

**Alternative flow:**
1. The user can choose to use a default name provided by the system for the table file.

**Exception Flows:**
1. Invalid table format or missing required information.
2. System error during the save operation.

**Post Conditions:**
1. The table is successfully extracted as a file with the specified name on the user's phone.
2. Confirmation of the table save and file extraction is displayed on the screen.




# Manage clock details

**Name:** Manage clock details 

**Brief Description:** This use case involves actions performed by an admin user to manage clock details in the system, including permission management and changing parameters.

**Primary actors:**
- Admin.

**Secondary actors:**
- Cloud server.

**Preconditions:**
1. Admin user is logged into the system.
2. Admin user has appropriate permissions for managing clock details.
3. Clock details are accessible and available in the system.

**Basic Flow:**
1. **Permission Management:**
   - Admin user selects the option to manage permissions for clocks.
   - The system displays a list of available clocks and their associated permissions.
   - Admin user selects one or more clocks to manage permissions simultaneously.
   - Admin user modifies permissions for the selected clock, such as access level, user restrictions, etc.
   - The system updates the permissions for the selected clock.
2. **Changing Parameters:**
   - Admin user selects the option to change parameters for a clock.
   - The system presents a list of configurable parameters for the selected clock, such as time settings, operational modes, etc.
   - Admin user modifies the desired parameters.
   - The system validates the changes and updates the parameters for the clock.
   - The system confirms the successful parameter change.

**Alternative flow:**
1. Admin user can select the "Select All" option instead of choosing individual clocks.

**Exception Flows:**
1. Invalid input or configuration during permission management or parameter change.
2. System error during the execution of permission management or parameter change.

**Post Conditions:**
1. Permissions for clocks are successfully managed as per the admin user's modifications.
2. Parameters for the selected clock are successfully changed according to the admin user's modifications.




# Log-In

**Name:** Log-In

**Brief Description:** This use case describes the process of a user logging into the application to access the functionalities related to the system.

**Primary actors:**
- User
- Admin

**Secondary actors:**
- Cloud server

**Preconditions:**
1. The application is installed and running on the user's device.
2. The user has valid credentials (username and password) to log into the system.

**Basic Flow:**
1. User launches the application.
2. The application presents a login screen requesting the user's credentials.
3. The user enters their username and password or uses a saved account.
4. The system verifies the credentials against the stored user database.
5. If the credentials are valid, the user will be able to see the homepage of the application. In addition, the system prompts the user an option to save their login credentials for future sessions.
6. The system grants access to the application's functionalities.

**Alternative flow:**
1. The user will be able to use another account (Google, etc.) to log in.

**Exception Flows:**
1. Invalid username or password entered.
2. Internal error in the DB.
3. Network failure during the login process.

**Post Conditions:**
1. Upon successful login, the user gains access to the application's functionalities.
2. If the user chooses to save login credentials, the system securely stores them for automatic login in future sessions.




# Load saved table

**Name:** Load saved table

**Brief Description:** This use case involves loading a previously saved table from the user's device.

**Primary actors:**
- User

**Secondary actors:**
- Device file system

**Preconditions:**
1. Login is completed.
2. A clock is selected.
3. A circuit breaker is chosen.
4. The user has previously saved tables on their device.

**Basic Flow:**
1. User selects the option to load a saved table.
2. The system retrieves the list of saved tables from the user's device.
3. User selects a specific table from the list.
4. The system loads the selected table onto the screen for editing or viewing.

**Alternative flow:**
- None

**Exception Flows:**
1. System error during the load operation.

**Post Conditions:**
1. The selected table is successfully loaded onto the screen.
2. User can proceed to edit or view the loaded table.

