Welcome to the RocketChat wiki!

Rocket Chat is an open source platform for implementing any organisation to their own team chat platform.
Rocket Chat integration steps with Docker for Ubuntu 16.04 LS are as below.

Step 1 : Login to Root user.
Command : Terminal > sudo -i > password > 

Step 2: Let update the system first using,
Command: > apt-get update.

Step 3: If don't have git on system then install git for cloning source files,
Command: > apt-get install -y git

Step 4: Using git clone the source code of Rocket Chat,
Command: > git clone https://github.com/RocketChat/Rocket.Chat.git

Step 5: Install Docker using command below,
Command: > curl sSL https://get.docker.com/sh - 

Step 6: Install Docker Compose using, 
Command: > curl -L https://github.com/docker/compose/releases/download/1.8.0/docker-compose- `name -s` -`name - m`
> usr/local/bin/docker-compose
        Or
Install Docker Compose using PIP 
> pip install -U docker-compose

chmod +x /usr/local/bin/docker-compose

Step 7: Installed Rocket Chat 
> cd Rocket.Chat

To check Docker is installed or not properly use, 
> docker 

Step 8: Start instance on Docker using, 
> docker-compose up
This will take time to start and configure Mongodb, hubotChat etc, 

Stop all services use, 
> docker-compose down

Step 9: Open web browser and type,
localhost:3000 Or ip address:3000.

Output :  
It will show you admin registration window.




