![](https://post-phinf.pstatic.net/20150501_280/kwonsunghoho_1430443520813Jyd0K_PNG/mug_obj_201505011025212826.png?type=w1080)Welcome to the R;E wiki!


![titleimg](https://postfiles.pstatic.net//MjAxODEwMzBfMzQg/MDAxNTQwOTA2MTE1OTYz.n1BZO8y3YunepJ3SpXWMRUhEkCgFtdl1SVtpleHPUxUg.0GamMEpY8tDtY50Nu5ps5pWU8PLSAb8J_OSCqASg4t0g.JPEG.dream4gstar/%ED%83%80%EC%9E%84%EC%BA%A1%EC%8A%90_RE.jpg?type=w773)


## What is R;E?

R;E is electronic time capsule that combines sensibility and IT technology that keeps users memories.


User can keep memories of family, friends, and my own.


The stored memory contents are stored in RE and the tine capsule will not open until the user-specified time.


The time capsules for each group are divided into security questions that share memories and assigned pin numbers.


This is also used when re-entry is opened by the time capsule.


RE is based on cloud services to enjoy memories anytime and anywhere.


If you are far away from your loved people and through RE, you can recall happpy memories together.

## Main Goal

- Limitied Service

  : Restrict access to cloud services that are available anytime, anywhere rather than for a period of time.

- Various File Type

  : Unlike the existing programs with the theme 'Type Capsule', it is possible to save various file types such as '.jpg', '.png', '.mp3', and '.txt', etc.


- Security

  : Unlike current security questions, security questions are used to express users' memories without uniformization. It also protects memories by adding pin numbers assigned to each room.
  
## Key feature

- Time capsule

  : R;E is an electronic time capsule that keeps users' memories safe up to a fixed data.

- File sharing in Group

  : Each group can store and share various types of contents such as photos, mp3s and videos.

- Notification through Mail

  : When the date is specified 

## Used technology for implementation

- JAVA

![Java](https://post-phinf.pstatic.net/20150501_280/kwonsunghoho_1430443520813Jyd0K_PNG/mug_obj_201505011025212826.png?type=w1080)


- MySQL

![MySQL](https://postfiles.pstatic.net/20110524_130/jjang2guna_1306163481152AmtK2_PNG/mysql_logo.png?type=w2)


1. Enter the main server
2. Create Room
3. join the Room
4. add file in 'R'

#### Enter the main server

![UI1](https://postfiles.pstatic.net/MjAxODEwMzBfNCAg/MDAxNTQwOTA4MTI2NTUy.tz8SWBHd99dxnmgXi11MnTYMUUlFUd1Mk4w3dZ33Jjgg.Ut0Fm_4d5FjhgMkMFNmuzGAmy3CnnehmcJF9qqEr_ZIg.PNG.dream4gstar/image_289071121540908106190.png?type=w773)

(image of prototype R;E)

First, user must enter the Name and E-mail address.

Name is used for identifier and E-mail is used for R(timecapsule)'s timeout notification.


![UI1-2](https://postfiles.pstatic.net/MjAxODEwMzBfMTcx/MDAxNTQwOTA4MTM3MjQz.6LURgKz7Lb0DTfqkKZl7K75gVA_T_r2SDmHzWS1Z7jAg.65fQBy1LgvcR50bJ5Vz7gE5qSNxXQotknFylQeRuKTgg.PNG.dream4gstar/image_8501816961540908106191.png?type=w773)

This is main interface. In this interface, user can choose the way to enter the room



#### Create Room

![UI2](https://postfiles.pstatic.net/MjAxODEwMzBfMTIz/MDAxNTQwOTEwMzcwMjU3.iTkK1UrhKfZMe_iOTeu2mIq978cyrA4hlenbpHmAP4Qg.6YC7fFD-IJg79gZXcVAqbD2_HtCigJN6Pe-spAQpMPsg.PNG.dream4gstar/UI1-2.PNG?type=w773)

If user click the 'Room' button, user can create the room as a 'Group Host'

![UI2-2](https://postfiles.pstatic.net/MjAxODEwMzBfMTU0/MDAxNTQwOTEwNzA0MDY2.ueOzIsvoRSSybISFt0C36hgg_wKKkTwb9WlIZVIImqUg.Zdav5vpMLPPVcQ9skv32hXrB94vtgsLbIFkFdmGdS3Ug.PNG.dream4gstar/image_7128483811540910667568.png?type=w773)

Before Creating Room, Host must set the room and timecapsule(R)'s imformation represent other user.

*'보안질문' is security question. it used for room password with FIN-number when other user join this room.

![UI2-3](https://postfiles.pstatic.net/MjAxODEwMzFfMTQ2/MDAxNTQwOTEyMDIzMDg0.Oi665BEaQ8lf1en2j-lM0h9IjCRBpL_ti74SUFjZE9Yg.Jq1waQbNDPLs16vkR0aOf0SUa2SlyE1kZIDbTD6C1jIg.PNG.dream4gstar/UI4.PNG?type=w773)

After all step, Host can create Room and connect to Room.
White textfield is used for chat
And each room have own FIN-number. Host can invite other user through PIN-number.




#### Join the Room

![UI3](https://postfiles.pstatic.net/MjAxODEwMzFfMzgg/MDAxNTQwOTEyNjQxNTY1.XrAI0FInLiCjj8ap1ww_aCfvLVXTKs-nxtq_1VJGmk0g.izpNBcYj3eOczAJwyaqIq4Wo2he1wSZ42eP3tCaL6gwg.PNG.dream4gstar/UI5.PNG?type=w773)

If user want a join the Room, enter the PIN-number that received by host. And click 'Entrance' Button


#### Add file in R

we provide 'Drag N Drop' function. just drag file and drop on image of egg.
then File add on list that bottom of egg.

(each group member only can add restricted number of file)

#### Opening time capsule

After time out, server send e-mail message to every group member.
And if all of group member rejoin the Room, time capsule is open
