## Introduction
This guide is written for instances of MargarineBot v1.3.0 to v1.3.2 and fixing a database issue when adding new users to the system. The users would be added to the users table but not to any of the other tables needed like fishing or awards. This in turn broke nearly all economy commands for these users as they didn't exist in those table.

After updating the dataManager file, there are two options to repair the system that the maintainer could take. One is to simply delete any faulty accounts and have the users re-daily back in (or a more extreme take is to delete the entire database and regenerate it). The second is to manually edit each user's profile within the database. Both options will net you the same result, but the latter option will take a little bit more time.

This guide will only provide SQL queries to send to the database. Maintainers will have to make their own scripts to send said queries. Personally, I use an SQLite browser ([this one to be specific](https://github.com/sqlitebrowser/sqlitebrowser)) which allows for me to run SQL queries without needing to make scripts.

## Check if the Database Needs Fixing
To begin repairs, we first have to identify which profiles are faulty. Since everything is tied to the user's Discord ID, comparing userID records from the users table to another table is key. 
  
`SELECT userID FROM users WHERE userID NOT IN (SELECT userID FROM fishing);`

Each entry that appears is one that has failed to be added properly. Thus, if there's zero, no fixing is needed. Otherwise, there's an issue.

## Option One: Deleting a Broken Profile
This one is quite simple. The query will take all of the broken profiles and delete them. Nothing much else to say about this other than a lot of data might potentially go without backup.

`DELETE FROM users WHERE userID NOT IN (SELECT userID FROM fishing);`

## Option Two: Repairing a Broken Profile
Unfortunately, due to SQLite limitations, fixing them all at once is not possible. So for each entry, you will have to manually run and repair with the following queries. This will add the information to the respective tables as if they were to have a daily command run successfully.

One word of caution: Make sure to change out the userIDs. This query is not protective of duplicates and will add in another copy if you aren't careful enough.

```
CREATE temp TABLE IF NOT EXISTS variables (Name TEXT primary key, Value TEXT);

INSERT OR REPLACE INTO variables VALUES ("userID", "303236614623068161"); <- Replace the second value with an ID to repair

INSERT INTO awards (userID) VALUES ((SELECT Value FROM variables WHERE Name="userID"));
INSERT INTO fishing (userID) VALUES ((SELECT Value FROM variables WHERE Name="userID"));
INSERT INTO harvest (userID) VALUES ((SELECT Value FROM variables WHERE Name="userID"));
INSERT INTO product (userID) VALUES ((SELECT Value FROM variables WHERE Name="userID"));

DROP table variables;
```
