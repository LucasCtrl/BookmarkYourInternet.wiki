It is relatively easy to install BYI on any platform.

1. Make sure that Node.js and Yarn are installed.
2. Download BYI
3. Install dependencies
4. And launch the server

If you don't know how to install NodeJS and Yarn, check this out

***

### 1. Node.js and Yarn are installed ?

To run BYI correctly, it is recommended to use the version 10.14.1 or higher of Node.js and version 1.12.3 or higher of Yarn.
To check which version you have on your computer/server, run the following two commands

```sh
node -v
# Should display: v10.14.1 or higher
yarn -v
# Should display: 1.12.3 or higher
```

### 2. Download BYI

Now we can download BYI. To do this, you have two options. The first is to download the latest release available on github, the second is to clone the repository.

#### Download the latest release

Go to the release page and download the source code (`.zip` or `.tar.gz`) and decompress the folder.

#### Cloning the repository

To clone the repository, just copy the command:

```sh
git clone https://github.com/LucasCtrl/BookmarkYourInternet.git
```

This will allow you to clone the master branch on your computer.

### 3. Install dependencies

Once the project is downloaded, you can install the necessary dependencies for its proper operation. To do this, go to the project folder and execute the command:

```sh
yarn
# or
yarn install
```

### 4. Launch the server

When the dependencies are installed, you can change the express server port by modifying it in the `config.json` file. Then, you can launch the web server with the command:

```sh
yarn start
```

When the server is on, go to the `localhost:8080` page, making sure to put the port you defined in the configuration file (the port is the number after the double dots in the url).