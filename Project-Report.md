ECE 287 Final project Report- Yue Li, Adam Stroh

https://www.youtube.com/watch?v=FTIG2bTEhxY


Game Description

Our goal was to create a game similar to “Space Invaders”. The object of the game is to move your player left and right at the bottom of the screen and avoid the enemies that are falling from the top of the screen. Also you must shoot the enemies to gain points. You start with five lives and every time you are hit by an enemy you lose a life. Once you lose all five lives the game starts over.  

Background

To start we needed to get the VGA working to display the game on the screen. For this we used code from a pong game. When we got the pong game working we were able to see that the parameters of the images worked like a x and y coordinates for the pixels on the screen. We were then able to change the code so it worked for the players and enemies for our game. To move a player or enemy you add to or subtract from the x and y coordinates.

For our enemies we started them at the top of the screen and when they are shot or when they reach the bottom of the screen they restart at the top. We used a random number generator for this so when the enemy restarts at the top they are located at a spot based off the random number and this makes them start at different location. 

At first when you shot you had to hold down the button or else the shot would stop. To fix this we used a counter that increased as the shot moved up the screen. When the shot moves up the screen a little bit it will then continue to move up the screen without having to hold the button.

For scoring and lives we had to get the program to know when collisions happen. For this we subtracted a life when the bottom of the enemy becomes greater than the top of the player and the enemy is somewhere between the left and right of the player. A similar concept is used for when an enemy is hit with a shot. The score and lives are displayed using the seven segment display on the DE2-115 board.     

How to write code:
    Firstly, we used VGA code from other students to display some objects, 
//player parameters   										
	localparam P2_L=31'd100;
	localparam P2_R=31'd125;
	localparam P2_T=31'd850;
	localparam P2_B=31'd875;
	assign Paddle2=((X>=(P2_L+P2In))&&(X<=(P2_R+P2In))&&(Y>=P2_T)&&(Y<=P2_B));
The above code is used to draw a rectangle represented player, the X is to control player’s position and size in horizontal axis, Y is to control its vertical position and size. Through changing X and Y, we change position and size of rectangle. In order to let it display in screen, we change its color to white by adjusting VGAR, VGAB and VGAG. 
Using similar way to draw many rectangles represented enemies. But the position of enemy should be top of screen and go down. In order to increase our project’s interest, I let enemy be the random position on the top of screen. 
//random number
	 always @(posedge clk or posedge rst)
	 begin
    if(rst==1'b1)
	 begin
        rand_num    <=10'b0;
		  count1<=32'd0;
		  end
		  
    else 
	 begin
	 	 		if((count1>=32'd160010000)&&((enemy1_B+P3In)>=31'd925))
				begin
					count1<=0;
				end
				if(count1<32'd160010000)
				begin
					count1<=count1+1;
				end
				
	 if(load==1'b1)
	 begin
        rand_num <=seed;    /*load the initial value when load is active*/
		  end
	if((load==1'b0)&&(count1>=32'd160010000)&&((enemy1_B+P3In)>=31'd925))
        begin
            rand_num[0] <= rand_num[9];
            rand_num[1] <= rand_num[0];
            rand_num[2] <= rand_num[1];
            rand_num[3] <= rand_num[2];
            rand_num[4] <= rand_num[3]^rand_num[9];
            rand_num[5] <= rand_num[4]^rand_num[9];
            rand_num[6] <= rand_num[5]^rand_num[9];
            rand_num[7] <= rand_num[6]^rand_num[9];
				rand_num[8] <= rand_num[7]^rand_num[9];
				rand_num[9] <= rand_num[8];
        end
            
end
end
    The above code is to generate 10 bit random number by shift register, this code can be found on the Internet. We use random number to make sure the position of enemy, therefore, every enemy have a different position, and when they reach the bottom of screen, it will appear in another random position on top of screen every time. 
    For shooting, we draw a smaller rectangle using same position with player rectangle, therefore, it would move with player rectangle. The below code is how we use pushbutton to control shot go to top of screen. When button signal is 0, the position of shot would continuously decrease until it hit enemy or reach top of screen. When its y position equals to 50, we write code let it come back to original position. 
if(((WireButton1==1'b0)||(count_shot>31'd10)) && (count==31'd200000))
					P1In<=P1In-31'd1;
				else
					temp<=temp;
				
				if((P2_B+P1In)<31'd50)
				   P1In<=31'd5;
				else
				   temp<=temp;
				
				if((P2_B+P1In)<31'd50)
				   count_shot<=31'd0;
				else
				   temp<=temp;
At the same time, when shot hit enemy, the score would increase, and shot, enemy need to back to original position. For this state, we write code that if their position is same, it means that shot hit enemy. Under this condition, write the rest code that let score increase and their position back to original position. 

Similarly, using same method to write the code about lives of player, at first, the live is 5, when player’s position is the same as enemy, the live would minus 1 shown in seven digital light in DE2 board. Below code is an example to increase score. 
if(((P2_L+P2In+shot_L)> (rand_num+enemy1_L))&& ((P2_L+P2In+shot_L)< (rand_num+enemy1_R)) && ((P2_T+shot_T+P1In)> (enemy1_T+P3In))&& ((P2_B+P1In)<(enemy1_B+P3In)))
				  score_get<=score_get+5'd2;

Finally, when live is 0, the screen would become black by writing a code that let color of all screen become black. 


Result:
    This is interface of our video game, the button rectangle is player, rectangle in the middle of screen is enemies. 

https://drive.google.com/drive/folders/0BzpmgcstqemcOEhBWUlqNFlqY1k


This is DE2 board, we use this to connect VGA signal and play this game, the left two push buttons is to control position of player, the third is to shot. And left number is lives of player, right number is score you get in this game. 

https://drive.google.com/drive/folders/0BzpmgcstqemcOEhBWUlqNFlqY1k

Conclusion: 
    All in all, our project is to use verilog code and FPGA to make a video game like space invader. In this report, we describe the background of project and how to play this game through DE2 board, and we also explain essential code’s function and how we write this code. In addition, we put pictures of our running project to help audience understand it more easily. However, as a video game, our visual looks bad, we just use rectangle to represent player and enemies, maybe we could try to know how to insert picture or how to draw a flight shape in VGA, which could improve our project much more. 
