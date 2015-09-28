Functional Specification
These functional specifications assume that the application is running on the correct operating system platform with the correct version of the Microsoft .NET Framework and that there are no networking restrictions that may impede the application's ability to retrieve or store data, or send email notifications.

In all cases, if a user executes the application with valid email addresses and a server address, when the application encounters an error condition, it will send an email message to the specified recipient.  If a user executes the application without the source email address, target email address, and/or mail server, the application will continue to function but will not send notifications if errors occur during execution.  If the application is unable to send mail for any reason, the application will create an entry in the Windows Application event log.

When a user executes the WeatherScraper application on the command line or via scheduled task and defines a valid configuration file, destination folder, source email address, target email address, and mail server, the script will loop through the URLs defined in the configuration file, read the data, parse it, and store it in the destination folder.

If the configuration file exists but contains improperly formatted or invalid JSON, the application will stop execution and create an entry in the Windows Application event log with the following message: "You must specify a valid configuration file that specifies the weather data source URL(s)."

If the configuration file is valid, but one of the URLs is malformed, the application will create an entry in the Windows Application event log with the following message: "The system was unable to parse a URL in the configuration file."  The application will continue to function in the face of errors until or unless it reaches the last URL in the configuration file.
 
If the configuration file is valid, but one of the URLs contains an empty document, the application will create an entry in the Windows Application event log with the following message: "The HTML document returned by a configured URL is empty."  The application will continue to function in the face of errors until or unless it reaches the last URL in the configuration file.

If the destination folder for parsed data does not exist, the application will stop execution and create an entry in the Windows Application event log with the following message: "You must specify a valid path in which to store the weather data file(s)."  If the destination folder exists, but the application is unable to write files to it, the application will stop execution and create an entry in the Windows Application event log.

If, for any reason, the application is unable to write the parsed weather data to a file in the specified destination folder, the application will stop execution and create an entry in the Windows Application event log.

If a user executes the application using the -h or --help command line argument or no command line arguments, the application will display a message that describes the available options.