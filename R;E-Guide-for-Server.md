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

![sql](https://blogfiles.pstatic.net/MjAxODEyMTBfMTAw/MDAxNTQ0NDUxNDY4ODE2.A_pFz8atQyslJ2rns1rRrfUM0K5pOXU9el9pfvvfAnEg.7UXX670SSfIAcKQArrRtcIq_9G4pwQNYMIlnzE5gjIUg.PNG.sg51230/sql.PNG)

Set the .jar file to buildpath in R;E.

![db](https://blogfiles.pstatic.net/MjAxODEyMTBfNzAg/MDAxNTQ0NDUxMTg5MTc1.l5XQOWftXAb3jReNCDK0tOF0Oz5N90be61PXp6CqHs8g.m8_2xP3T9kalAMk-k6SnUwBB3930dfCb68jr6VlPr6Yg.PNG.sg51230/db.PNG)

BUT C:\\ cannot be stored directly below!

### Mail Server

The server that sends mail to users.

Import the mail.jar to buildpath in R;E.

![mail](https://blogfiles.pstatic.net/MjAxODEyMTBfMjE2/MDAxNTQ0NDUxMTgyMjI5.65P3d-ADEzTTFX8uH8t_nf60Qu85hFUEeq_XGP-_bfIg.1Gcn-oM_jj_NykVaHvNU9TrqtKcopzd4ebT_5fUB4jEg.PNG.sg51230/mail.PNG)

Modify your ID and password.

BUT C:\\ cannot be stored directly below!


## 2. Overall structure of Socket connections

RE Server -> waiting room

                 - (before time matches) -> chat room, file room.

                 - (after a time matches) -> chat room, file sender room

! RE server runs sequentially according to the above procedure !