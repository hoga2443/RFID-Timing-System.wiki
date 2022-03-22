Welcome to Race Timer!

# Main

The main tab is where you will spend most of your time during an event.  It allows you to manually start the race, manually record when participants finish, and shows data from the readers on runners' finish times.

## Gun Times
At the top left are Gun Times.  Click the "Gun" button to record the start of a race.  The time (UTC) will appear in Gun Times.  Enter the race (e.g. 5k) beside the appropriate gun time.  Each participant's elapsed time will be calculated based on the difference between their finish time and the Gun Time for their race.

## Tags & Times
Tags and times shows the tag number and the elapsed time for each participant recorded by the RFID system.  Beneath Tags & Times is the last tag seen by the RFID system.

## Finishes
Finishes allows you to manually record the finish time of each runner in case their tag is not ready by the RFID system.  Click the "Finish" button as each participant finishes, and enter their bib number beside their respective finish time.  When desired, click on the "Save Finishes" button to save them to the database.

## DNS & DNF
At the bottom left is an area to enter bib numbers for runners who Do Not Start (DNS) or Do Not Finish (DNF).  The purpose of tracking DNS & DNF runners is to enable an accurate list of runners still on the course.

# Finishers
Finishers is a list of all finishers and their respective times.

# Outstanding
Outstanding is a list of all runners who are still on the course.  That is, runners who have not finished and have not been indicated as DNS or DNF.

# Results
Results breaks down those who finish into award groups.  That is, top 3 for each race and sex and top 3 for each timing division.

# Drawing
Drawing presents a random list of participants (bib numbers and names).  Click on the "Random" button to generate (or regenerate) the list.

# Reader
Reader displays data received from the RFID reader.

# Settings
Settings allows you configure application settings.
Reader IP Address is the IP address of the RRID Reader.
SLLURP Path is the directory into which SLLURP is installed.
Participant DB Connection String is a valid [Connection String](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/connection-string-syntax) where participants are stored. Type allows you to specify whether the database is an MSSQL, MySql, or SQLite database.
Result DB Connection String is a valid [Connection String](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/connection-string-syntax) where results are stored.  Type allows you to specify whether the database is an MSSQL, MySql, or SQLite database.
The "Reset Program" button allows you to reset all times, tags read, etc.
The "Reset Reader Statistics" button sends a command to the reader over SSH to reset reader statistics.
The "Reboot Reader" sends a command to the reader over SSH to reboot the reader.
