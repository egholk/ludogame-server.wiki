# Product backlog
Server class
Client class
Lobby class
Dice class
Game piece class
Rules for the game
Turn mechanism
Winner conditions
# Sprint backlog
##  For sprint 1 should these product backlogs be done:
Make the foundation of the server class
Make the foundation of the client class
Implement a dice class for the client
Implement a game piece class for the client
Start on the lobby class for the server

After sprint 1 it was concluded that the lobby class should be moved to the client instead of the server.

None of the above tasks was marked done. The foundation of the server and client class was made, but the rest was not finished.

##  For sprint 2 should these product backlogs be done:
Complete the server class
Complete the client class
Implement a dice class for the client
Implement a game piece class for the client
Implement the lobby class for the server
Rules for the game
Implement a turn mechanism
Winner conditions

Sprint 2 ended with a somewhat finished product. The rules for the game were not implemented and a turn mechanism was cancelled due to limited time. The game is therefore without rules and the players can move the game pieces whenever they roll the dice.

## Sprint 1 (15/10/18-21/10/18)

What can be done this sprint?
We can split up the work and collect what is needed for the project. We can also make a somewhat use case diagram to get an overview of what is needed and make sure we all agree on the work ahead.
How will the work get done?
By each collecting knowledge and applying it carefully. Also to work together and communicate what we do and have to get done and how we each do it.
Sprint goal
To make a dice class, create a board with every placement needed for the game pieces, create game piece class, write the start of the server and client and create a lobby class.
Sprint review
We did manage to get most done within the week, some places will need a touch-up but other than that we got the foundation on what we need. Still a lot more to get done in each.
Sprint retrospective
We should communicate more and work more intensely, even if it means putting other courses aside for now.

## Sprint 2 (22/10/18-28/10/18)

What can be done this sprint?
We can finish the server and client, connect them together, complete all the classes and make a game which works.
How will the work get done?
By focusing on only this project for almost the entire week.
Sprint goal
To complete all classes and have the game work with a server and up to 4 clients.
Sprint review
We managed to finish the game and get in to work almost as planned. We wanted more rules and for it to be an actual ludo game, but because of 2 lost team members and in the end only the two of us remaining, sacrifices on the game had to be made and it instead became a “speed” ludo game with little to no rules.

### Daily scrum
Answer these questions every day	 	 		
What did I do yesterday that helped the Development Team meet the Sprint Goal?
What will I do today to help the Development Team meet the Sprint Goal?
Do I see any impediment that prevents me or the Development Team from meeting the Sprint Goal?
						
# 16/10/18

## Nikolaj: 
Yesterday I started on the client class, but did not manage to get very far. The focus for me today will therefore be the same, which figuring out how to make the player and game piece class for the client class. I am not really sure how to do it, but hopefully I will find out soon. Otherwise, then I will need some help.

## Kalina: 
This day i did not contribute much since i travelled the whole day.

# 17/10/18

## Nikolaj:
Yesterday I continued the work on the client class. I was struggling again to figure out the overall structure of the class. I am however optimistic and will therefore continue with finding a solution for implementing the client, player and game piece classes. The one thing preventing me from meeting the Sprint Goal is therefore if I get stuck again.

## Kalina: 
This day i did not contribute much either since i travelled the whole night too

# 18/10/18

## Nikolaj: 
Yesterday I was working on the client class and managed to get a better overview of how to implement the different classes. Today I will work on the same as yesterday.			 				
			
		
## Kalina: 
From this day until monday the 22 th. I had strong migraine and had great problems focussing.



# 19/10/18

## Nikolaj: 
Due to other things, today’s tasks for the project is paused and therefore nothing will be done.				 				
		
## Kalina: 
Migraine.

# 20/10/18

## Nikolaj: 
Due to other things, today’s tasks for the project is paused and therefore nothing will be done.				 					
		
## Kalina: 
Migraine.

# 21/10/18

## Nikolaj: 
Due to other things, today’s tasks for the project is paused and therefore nothing will be done.
		
## Kalina: 
Yesterday I did not get much done and wanted to do some of the work appointed to me. I want to start and find all the locations on the board in which the game pieces could be placed during a game of ludo. The only thing preventing me is my still very uncomfortable state.

# 22/10/18

## Nikolaj: 
Today’s task is to get a board displayed in the client and placed the different game pieces. I don’t really see anything that prevents me from doing this, as I know what to do.	 
		
## Kalina: 
Yesterday I finished half of my task of finding the locations, today I plan on finishing the task at the very least. Nothing special prevents me, since my migraine is almost gone and I know what to do, it just takes some time.

# 23/10/18

## Nikolaj: 
Yesterday I finished working on implementing a board with placed game pieces. Today I’m going to make a game piece class, as the game pieces placed in the client class. If there is time, I will also work on implementing a dice class, for generating a random number. I know what to do, so nothing really prevents from contributing towards the sprint goal.	
		
## Kalina: 
Yesterday I finished finding the location and today I plan on writing the code for connecting the client and server, also making the lobby with a start game button. The only thing preventing me is that I am not yet sure on how to make the lobby.

# 24/10/18

## Nikolaj: 
Yesterday I finished the dice class and made a class for game pieces. Today I’m going to focus on input from the player in the form of mouse clicks. I know what to do, so nothing really prevents from contributing towards the sprint goal.
		
## Kalina: 
Yesterday I finished connecting the server and client, with the code we have for now. I did not finish the lobby since I was unsure on how to finish the last part missing. Today I plan on focussing on the PCSS assignment and also read some of the readings I missed while being ill.

# 25/10/18

## Nikolaj: 
Yesterday I implemented well functioning functions for reacting to input from the player. A dice button was made, and when the player clicks on it generates a random number between 1 and 6, which then is illustrated by a picture of a dice. When the player clicks within the borders of a game piece the game piece moves in relation to the value of the dice. Today I’m going to focus on how to send data to server and get data from server in terms of the client. I think I know what to do, but if I don’t then I will ask for help.
		
## Kalina: 
Yesterday I did not focus on the project. Today I plan on finding out how to make the game pieces move within the locations that the board/game allows. We agreed on using an array. I will try to make an array with x and y locations for the game piece and make it move using a for loop.


# 26/10/18

## Nikolaj: 
Nothing new was added to the game yesterday. The day was focused on finding information about the networking part of the game. Today I’m going to use this knowledge to create a lobby that sends data to the server and receives some data. I know what to do, so nothing really prevents from contributing towards the sprint goal.	 				
			
		
## Kalina: 
Yesterday I tried making the array, game piece for test and a for loop to go through the locations. However, I failed in making it work at home. I plan on making all the arrays and for loops for all the 4 colours/players. We plan on putting all the pieces together and finishing the project.

# 27/10/18

## Nikolaj: 
Yesterday I created a lobby, but it didn’t send data properly to the server. The goal for today is therefore to make this sending and receiving of data work properly. After that I’m going to help with other problems in order to complete the project. 				
			
		
## Kalina: 
Had a lot of problems yesterday with communication between the server and client. Today I plan on making it work. The thing preventing me is that we both are unsure on how to fix the problem for now.

# 28/10/18

## Nikolaj: 
Yesterday I managed to finish the lobby, which included sending and receiving data to and from the server. Then I tried help with fixing other problems, which involved sending values between the server and client. Today I’m going to help with finishing the project. 			
		
## Kalina: 
Yesterday I did make the communication work and the pieced was able to move, I however found mistakes in the coordinates in the array and have to fix that today, also put it together with the finished lobby. Today I plan on making everything work and also create the diagrams necessary.
