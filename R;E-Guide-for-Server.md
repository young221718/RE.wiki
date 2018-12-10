## 1. Instructions for server


### RE Server

This is the main server of the R;E program.

### DB Server

The server that manages the database.

Import the RE_DB.sql.

Set the .jar file to buildpath in R;E.

BUT C:\\ cannot be stored directly below!

### Mail Server

The server that sends mail to users.

Import the mail.jar to buildpath in R;E.

Set your ID and password.

BUT C:\\ cannot be stored directly below!


## 2. Overall structure of Socket connections

RE Server -> waiting room

                 - (before time matches) -> chat room, file room.

                 - (after a time matches) -> chat room, file sender room

! RE server runs sequentially according to the above procedure !