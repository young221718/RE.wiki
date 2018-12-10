## 1. Instructions for server


### RE Server

This is the main server of the R;E program.

public class ReServer {

	// if you want to change server's port number change final variable PORT
	private static final int PORT = 1234;

	public static void main(String[] args) throws Exception {
		System.out.println("The RE server is running.");
		ServerSocket listener = new ServerSocket(PORT);
		try {
			while (true) {
				new WaitingRoom(listener.accept()).start();
			}
		} finally {
			listener.close();
		}
	}
}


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