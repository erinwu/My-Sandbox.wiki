- https://bitbucket.org/coursepark/coursepark/pull-request/389

- https://bitbucket.org/coursepark/coursepark/pull-request/288

- scripts/transform_skills.bas is a VB macro for use in Excel. The spreadsheet Sharpe sends me needs some transformations to be a readable CSV, and it seemed like the best way to do it since MS excel has the facilities built in.. so I guess you can't really test it unless you have Microsoft Office. If you do, just open the spreadsheet attached to the JIRA ticket, go to the Developer > Macros tab, open the .bas file and run it.
    - copy \\coursepark.local\sites\coursepark\db\manual\course_skill.csv to C:\Users\Erin\Desktop\course_skill.csv"
    - copy \\coursepark.local\sites\coursepark\script\transform_skills.bas to C:\Users\Erin\Desktop\transform_skills.bas"
    - Developer > Visual Basic > import the script
    - change file path to the C:\Users\Erin\Desktop\course_skill.csv in vb script
    - Developer > Macros > Macros in: (select the correct tab file) > Run > (might need to rename the output file)
 