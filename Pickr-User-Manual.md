# Local Set Up

## Installing MongoDB

MongoDB can be installed from the following link https://docs.mongodb.com/manual/installation/ 

In the installation, we will be using the MongoDB daemon mongod and the MongoDB database visualizer Compass.

In the root directory of your computer, create a new folder called /data/db where the database information will be stored.

## Cloning the repository 

The project repository can then be cloned with the following command

```bash
git clone https://github.com/cs130-w21/21.git
```

# Running the application

First, initialize the database with the command

```bash
mongod --dbpath=/Users/yourname/data/db
```

In the backend folder of the repository run the command

```bash
npm start
```

In the frontend folder of the repository run the command

```bash
npm start
```

Now, the application will open up on your default browser on localhost:8000.

# Using the application

Pickr is an application for groups of users who are indecisive about different options. Pickr helps UCLA students pick places to study or places to eat by placing everyone in a group and having a voting/swiping session. Furthermore, Pickr also supports custom option nominations in situations where a group of students may be indecisive about other options.

Once the application starts, the Main Menu will be displayed on the home page.

<img src="https://github.com/cs130-w21/21/blob/master/screenshots/Pickr_Main_Menu.png" width="200" height="330">

On the home page, users will have the option to either join a room or create a room of their own.

If a user clicks on the Create a Room button, they will be redirected to the create a room page.

<img src="https://github.com/cs130-w21/21/blob/master/screenshots/Pickr_Create_Room.png" width="200" height="330">

In the Create Room page, the owner can select three different options. The first two options are for swiping on UCLA locations for places to eat or for places to study. The third option allows for custom user nominations so that voting can be done on any nominations put up by users in the group.

<img src="https://github.com/cs130-w21/21/blob/master/screenshots/Pickr_Create_Room_2.png" width="200" height="330">

Once the options are selected and the create room button is clicked, users will be redirected to the actual room where it will display the unique room code of the room that they can share to their friends so that friends can join the session. 

If one of the default UCLA room options is selected, swiping immediately begins for the user. In addition, the room code will be displayed at the bottom so that the room can be shared.

<img src="https://github.com/cs130-w21/21/blob/master/screenshots/Pickr_Swipe_Default.png" width="200" height="330">

If the custom option is selected, users will be able to nominate their own options. The room code will also be displayed at the bottom. Here, users can add as many options as they like. Once they are finished, they can click the done button to be redirected to the swiping/voting stage.

<img src="https://drive.google.com/uc?export=view&id=1puDPx_RbnuXAaTEmsfqAixHTPJzNLPi-" width="800" height="450">

If another user clicks on the Join a Room button, they will be redirected to a page where they can enter a room code to join another friends' session. Then, they will also be redirected to the nomination stage where they can add their own options they would prefer.

<img src="https://drive.google.com/uc?export=view&id=1-pEZBuVpPwBKsmS5TNUWc9S6gn-TGueZ" width="200" height="330">

If any user finishes their nominations while the other users are still nominating, then there will be a waiting page.

<img src="https://drive.google.com/uc?export=view&id=1AjYMCJWQ3pjydnlhN_wYqFCO-OTAe9PK" width="200" height="330">

Once all users are ready, the swiping/voting begins!

## Swiping 

Users can then swipe right to vote yes if they like an option and swipe left if they do not like an option. 

<img src="https://drive.google.com/uc?export=view&id=1i1XESnK5XZM2Yo1gOFzEUhpx8vkrYLHn" width="200" height="330">

If any user finishes swiping early, they will be placed in a waiting state while others are still deciding on the options.

<img src="https://drive.google.com/uc?export=view&id=1GhA323zC9y-2PdXDz9pn7MTDrDe75dWK" width="200" height="330">

Once all users are done swiping, we have the results!

## Results

Once the votes are in, the app has decided! The results are displayed with the vote counts and there's a button to return to the Main Menu once again.

<img src="https://drive.google.com/uc?export=view&id=1KugeDeKk3LskBTeXrMA-48B9EtNMn_75" width="200" height="330">





