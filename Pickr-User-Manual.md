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

