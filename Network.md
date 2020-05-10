# Remember
* Never forget to register your Classes
* Always have the same order of registered Classes in ClientConnecter AND TestServer

# Setup Server
1. Build .jar File with Gradle (In Android Studio left there is a gradle button, then you have to go localtestserver --> 
Tasks --> build [but clean first!!!])

2. Start Putty and WinSCP and connect to the Server 

3. ps-u , to show all Process

4. kill the localtestserver with **kill [PID from localtestserver]**

5. Put the new localtestserver.jar File on the Server

6. Type in command "bash StartServer.sh"

If you want to see what happens on the server start the server with:

**screen -d -m java -cp localtestserver.jar com.group7.localtestserver.Main**