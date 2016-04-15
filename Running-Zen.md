# Dependencies
To run Zen you must first install the dependencies, [MongoDB](https://mongodb.com), [Node.js](https://nodejs.org) and [NPM](https://npmjs.org). Alternatively, if you don't want to run a MongoDB server locally, you can use a free instance from [mLab](https://mlab.com).

**Linux**

Run the following command in your terminal:

```$~/>sudo apt-get install nodejs npm mongodb```

**OSX**

Run the following command in your terminal:

```
$~/> brew install node
$~/> brew install mongodb --with-openssl
```

**Windows**

Navigate to [Nodejs.org](https://nodejs.org) and follow the instructions to install Node.js and NPM. Then navigate to [MongoDB.com](https://mongodb.com) and follow the instructions to install MongoDB.

# Downloading Zen

To download Zen you can either clone the repository using `git clone https://github.com/lukem512/zen.git` or download an zipped folder from the [releases](https://github.com/lukem512/zen/releases) page. Once you have downloaded the platform navigate to the folder in your terminal.

# Configuration

You can now make any changes or customisations to Zen. Make sure you edit the [configuration file](Configuration file) to include your database and admin credentials.

# Deployment

Before you can run your application you must first run the install command. This installs any NPM dependencies and prepares them for display. To do this, run the following command from a terminal.

```
$zen> npm install
```

The platform can now be run using:

```
$zen> npm start
```