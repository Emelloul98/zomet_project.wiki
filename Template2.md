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

