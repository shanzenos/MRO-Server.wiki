Here is a basic tutorial on Server Setup:
## Part 1: DATABASE TUTORIAL

### 1. Pre-Req files
Make sure to setup the pre-requisites:
* [MySQL](https://www.mysql.com/)
* [NodeJS](https://nodejs.org/en)
* [Server Data](https://archive.org/download/metal-rage-online-client/MetalRage%20Online/MRO%20ServerData/Server%20Assets.7z)

-Optional-
* [Windows 11+ Game Client Fix](https://github.com/shanzenos/Metal-Rage-Online-Win11-Fix/releases/tag/Release)

### 2. Configuring your MySQL database
Now you'll begin configuring an instance of MySQL, your database's engine which powers it. If you know what you are doing, feel free to skip this section, if not follow the steps below:

1. Choose detailed configuration.

2. If you are running the server off a computer, choose developer machine. If you are running the server on a real server, choose server machine.

3. Choose multifunctional database.

4. Leave the INNODB settings default.

5. Choose manual setting, whatever that's above 2 for concurrent connections (really doesn't matter this is for remote DB access).

6. Enable TCP/IP networking must be ticked, port number should be 3306 default, tick add firewall exception for this port IF you want to remotely connect to your database. Enable strict mode.

7. Standard character set.

8.  Install as windows service, service name should be MySQL, make sure launch automatically is still ticked.

9.  Here you can set database password and enable remote access, only set it up if you know what you are doing. Any password you set here will need to be re-used in the later tutorials where indicated. If you do not wish to use a password, uncheck modify security settings and hit continue. 

10.  Hit execute and your MySQL service + config should be completed.

### 3. Accessing your MySQL instance and creating your database
Use whichever database management tool you want, this guide however will assume you're using a GUI based database tool. 
(I recommend ValentinaDB)

Once you connect to your database instance, 

1. Create a database named "mro"

2. Load the SQL database file from the project:[MRO Database](https://github.com/shanzenos/MRO-Server/blob/main/Metal%20Rage%20Online%20Server/metalrageserver.sql)

3. Now the database will be fully populated with the table structures & data.

## Part 2: SERVER EMU SETUP

### 1. Port Forwarding
You must forward the following ports on whatever IP you will be hosting the server from.

(TCP & UDP for both)
* Server Port: 9211
* Game Port: 30907

These ports are set in "server.js".

### 2. Add the server data
You will need to add the contents of the server data package [here](https://archive.org/download/metal-rage-online-client/MetalRage%20Online/MRO%20ServerData/Server%20Assets.7z).

Copy the "decrypted" folder, keys.bin & cache.bin files inside the server's gamefiles folder: `"Metal Rage Online Server\static\gamefiles\"`.

### 3. Running the server
From here, simply run the "Start Server.bat" file. If any dependencies or packages are missing the server will request to automatically download them & restart.

After that you should be able to connect to the server in-game. Add new accounts as needed to the database (registration implementation will come soon).

And that's all for setting up.

