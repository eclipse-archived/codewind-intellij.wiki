A technical overview of the Codewind IntelliJ IDE Plug-ins

# Gradle project
* UI and Core in one gradle project, but two source folders
  * org.eclipse.codewind.intellij
    * `dev/src/main/java/org.eclipse.codewind.intellij/core`
    * `dev/src/main/java/org.eclipse.codewind.intellij/ui`
      * exception - `dev/src/main/java/org.eclipse.codewind.intellij/core/launch` has a bit of UI in it 
* Filewatcher plug-in dependency:
  * As a runtime library dependency in the lib folder:
    `dev/src/main/java/org.eclipse.codewind.intellij/lib`
  * See `dev/build.gradle` to see how the file watcher jars get copied over
* Like Eclipse, there is a plugin.xml where you can add extensions and dependencies.
  * `dev/src/main/resources/META-INF/plugin.xml`
  * See [Plugin Dependency Compatibility](https://www.jetbrains.org/intellij/sdk/docs/basics/getting_started/plugin_compatibility.html)
* Test plug-in:
  * No tests yet

# Core classes
### The following classes are based on the classes from the [Codewind for Eclipse](https://github.com/eclipse/codewind-eclipse) plugin.

### Interaction with Codewind

* These classes interact with Codewind:
  * **CodewindConnection:** This class calls the REST APIs. This class is shrinking as more `cwctl` calls are used instead.
  * **CodewindSocket:** This class receives events from Codewind.
  * Various CLI utility classes, including **CLIUtil**, **InstallUtil**, **ConnectionUtil**, **ProjectUtil**, and more, invoke the `cwctl` commands.

### Codewind objects
* **CodewindManager** It keeps track of the installation status of local Codewind.
* **ConnectionManager** keeps track of all of the connections to Codewind instances. It also takes care of restoring connections when IntelliJ starts up. (**Note** in Eclipse, the class is `CodewindConnectionManager`)
* **CodewindConnection** represents a connection to a Codewind instance. It keeps track of the applications associated with the connection. It also makes REST API calls.
* **LocalConnection** represents a local connection.
* **RemoteConnection** represents a remote connection and handles authorization.
* **CodewindApplication** represents a project in Codewind.
* **CodewindIntellijApplication** contains IntelliJ specific function, such as launching a debug session.
* **RemoteEclipseApplication** contains IntelliJ specific function that is modified as needed for remote applications.

# Codewind Tool Window
The main component of the UI is the Codewind
- This view displays the connections and projects along with their current status.
- All of the actions are available from this view for the root (create a new connection, etc.), the connections (create project, manage template sources, etc.), and the projects (open the monitors, build, etc.).
- See the **CodewindToolWindow**, **CodewindTreeNodeCellRenderer**, and **CodewindTreeModel** classes.

# View context actions
- All `AnAction` actions are added to the view dynamically via a mouse listener on the Tree.  See **CodewindToolWindow**.
- Actions can be greyed out by implementing the `update` method in the AnAction
- If an action is supported for a particular object, but it is not currently available, it is greyed out 
and disabled. For example, the Attach Debugger action is disabled if a debugger is already attached.
- **Important:** Because the actions are added dynamically, the decision to add an action or not must be fast. A REST API cannot be called to add an action.

# Other actions
These actions are supported outside of the Codewind view:
- A new Codewind project can be created using **File**>**New**>**Codewind Project**. A connection page **still** needs to be added to the beginning of the wizard if more than one connection is available to choose from. See
[Issue 2904](https://github.com/eclipse/codewind/issues/2904)

# Welcome page
- There is no welcome page at this time.
- However, when a project is created in Codewind, if there is a readme.md file, IntelliJ will open it automatically.

# Project Overview Tool Window View
- The Codewind view has limited space. The Project Overview page is provided so users can see all of the relevant information about your project.
- This page is NOT opened automatically when a project is created or added, unlike for Eclipse and VS Code.
- There is also an action on the project to open the Project Overview.
- It was decided not to provide actions in multiple places so users can't make changes to a project from the overview page, only from the Codewind view using the menus.
- Project Overview pages are closed automatically when a project is removed from Codewind.
- The overview page is implemented as a Tool Window and a Form, `AppOverviewFrame`.  See also the task `OpenAppOverviewTask` which launches the view.

# Updating the UI
- When changes are received through socket events from Codewind, the UI is updated by calling the `UpdateHandler` and passing in the changed item, such as root, connection, or project. If the changed item is known, it is best to pass it in otherwise everything will get updated.  This `UpdateHandler` mirrors the version from Codewind for Eclipse.
- Listeners can be added to the UpdateHandler for anything else that needs to be notified of updates (project overview pages, welcome page).
- All elements in the Codewind view have a Refresh action that users can use if anything gets out of sync.

# Project Logs - Log Files Tool Window
- The user can display all of the logs for a project.  Currently you cannot select individual logs to display. It is Show All or Hide All.
- All logs appear in the Log Files tool window/view, where the user can switch between them using the combo box menus
- There is a button toolbar where you can wrap the text, scroll to the bottom, print the file, clear the view, select help, and close the view
- The main class is `SocketConsole`. `SocketConsole` has an update method that is called when a log update event is received on the socket.
- When the Log File view is opened but not selected, and if a log file changed, then the user will get a notification message. See `LogsViewNotifier`
- Consoles for a project are removed automatically if the project is removed from Codewind.
- IntelliJ's `ToolWindowManager` gives you a list of opened logs for a project.

# Debugging
**Java**
- The built-in Eclipse Java debug support is used for Java projects.
- See `CodewindLaunchConfigDelegate`.
- A source path computer, `CodewindSourcePathComputer`, maps between the Codewind project and the Eclipse project.
- For other languages, register debug launchers on the `CodewindCorePlugin` class, which can be turned into an extension point if needed in the future.
**Node.js**
- Registered as a debug launcher with `CodewindCorePlugin` (`NodeJSDebugLauncher`)
- Eclipse doesn't include built-in debug support for node.js, so a wizard is included.
  - Allows the user to select a chrome based browser to use for debugging.
  - Provides the link to copy and paste into the browser to start the debug session.
  - **Note:** The tools cannot open the browser at the link as Chrome does not support this.
**Remote**
- For remote debugging, the debug launcher sets up a `kubectl` port forward before setting up the debug session.
- For Java, the port forward process is added to the debug launch.
- For Node.js, the port forward is created as a separate launch.
- If the user disconnects the Java debug session, the port forward is automatically terminated.
- For Node.js, if the user ends the debug session in the browser, they will have to the Debug view in Eclipse and terminate the port forward manually.

# Preferences
A single preference page is available for Codewind. The page features some generic preferences:
- Timeouts for installing, uninstalling, starting, and stopping local Codewind.
- Enabling and disabling the support features.
  - When enabled, actions for support features, such as setting the PFE log level, are added to the appropriate menus in the Codewind Explorer view.
- Chrome-based browser to use for Node.js debugging.

# Other UI components
- Drag and drop a project from one connection to another.
- Double-click actions on elements in the Explorer view to install or start local Codewind, connect a disconnected remote connection, or open an application in the browser.
**Dialogs and wizards**
- Dialogs and wizards are included for managing template sources, managing image registries, and more.
- Context sensitive help provides a link to the main Codewind documentation. All dialogs and wizards should use it: `PlatformUI.getWorkbench().getHelpSystem().setHelp(parent, CodewindUIPlugin.MAIN_CONTEXTID);`
- **Reminder:** For all Eclipse dialogs and wizards, do not make any changes until the user finishes the dialog or wizard.

# Development
- Use the usual Eclipse logging. Only **info** and **error** are currently available.
- Use the utility to download the latest `cwctl` and `appsody` executables:
  1. Expand the `org.eclipse.codewind.core` plug-in.
  2. Right-click `updateBinaries.launch`.
  3. Select **Run As**>**updateBinaries**.

# Accessibility
- Standalone labels are not accessible. If the label is short, use a group with a title. Otherwise, use read only text. For read only text, fix the background, or it won't look good in dark mode or on a Mac. See the `IDEUtil.normalizeBackground` utility.
- For editors, the `normalizeBackground` does not work. Add a paint listener to the control. `IDEUtil.paintBackgroundToMatch` is the relevant utility.
- Controls inside of tables are not accessible.
