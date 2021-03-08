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

Once the application starts, the Main Menu will be displayed on the home page.

![image](https://drive.google.com/uc?export=view&id=1ZSVIc82sKUI_uHtQpHK7bNuU5B7xfgk0)

On the home page, users will have the option to either join a room or create a room of their own.

If a user clicks on the Create a Room button, they will be redirected to a new room with a room code they can share with their friends to join the same session.

![image](https://drive.google.com/uc?export=view&id=15UyzMTLzK_xOcIlSLXEDp-7k_TGAHZKa)

If a user clicks on the Join a Room button, they will be redirected to a page where they can enter a room code to join another friends' session.

![image](https://drive.google.com/uc?export=view&id=1-pEZBuVpPwBKsmS5TNUWc9S6gn-TGueZ)

