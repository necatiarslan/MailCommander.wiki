As I am a data warehouse developer, I have frequently running jobs when I'm not at office.
So I must check job status when I'm eating, watching tv or any where else.

![](https://github.com/necatiarslan/MailCommander/blob/master/Doc/2018-11-09_15-13-49.png)

With this application you can check your job status via mobile (any) mail application.
The main idea is that;
1. Send your job mail address, a mail, subject Like "MC TABLES"
2. Mail Commander Reads your outlook inbox and detects the "mail command" starting with MC.
3. Runs the query that you set before.
4. Returns you the query result data via mail. (Example below)

To set up Mail Commander
Download Latest Version zip file
Open it to any folder
Write your database servers to MailCommander.exe.config
Add your Mail Commands (you must set a Command, Server, Description and Sql Query)
Send You a mail Like "MC TABLES"
MailCommand Supports Ms Sql Server and Oracle Databases.

Not1: Work with .Net 3.5+
Not2: Tested with Outlook 2010,2013


