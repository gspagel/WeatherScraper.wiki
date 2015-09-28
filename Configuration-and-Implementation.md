# Configuration and Implementation
## Configuration
The WeatherScraper application must be executed from the operating system console.  It relies on two pieces of information to function properly:

1. A file that contains the URLs from which the application will retrieve data, written as a JSON object array
2. Command line arguments that specify the absolute paths of the configuration file and the destination folder for the parsed weather data file

Although you may also specify a source email address, target email address, and mail server for error notifications, the application does not require this information.
### Configuration File Format
The configuration file must use valid JSON to specify the URLs from which to gather weather data.  For example:

    [{"Url":"http://www.cet2.ca/CET2_history.html"},{"Url":"http://www.cynr.ca/CYNR_history.html"}]

The file must be readable by the user account under which the application executes.
### Command Line Arguments
The application accepts several command line arguments to assist with configuration.  The following is the output of the help command (weatherscraper.exe -h):

    Usage: weatherscraper [OPTIONS]

    Options:
      -f, --file=FILE              the configuration FILE to use
      -p, --path=PATH              the PATH to which the system will save the data file
      -h, --help                   show this message and exit
      -mf, --mailfrom=FROM         the email address FROM which the system sends notifications
      -mt, --mailto=TO             the email address TO which the system sends notifications
      -ms, --mailserver=SERVER     the SMTP SERVER through which the system sends notifications

If an argument value contains spaces, be certain to enclose it in quotes.
### Other Considerations
The application makes the following assumptions regarding the information provided at runtime:
* The specified destination folder is writable by the user account under which the application is running
* The specified mail server accepts requests to send mail on the standard TCP port (25) and does not require authentication
* The email address to which the application sends notifications is an individual address or a mailing list address; the command line only accepts one address
* The Windows Application event log is writable by the user account under which the application is running
## Implementation
The business requirements specify that the application must run at 10 minute intervals.  To meet this objective, you must create a scheduled task.  The procedure is beyond the scope of this document, but [details are available online](https://technet.microsoft.com/en-us/library/cc748993.aspx).