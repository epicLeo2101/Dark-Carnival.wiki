# Basic Metrics <br/>
I'll mention a brief common metric measurement for quake. It is important to know, but the metrics I'm measuring are different. Thus, if you like to know go and ahead and read, but if you're interested in the test I made to make my map skip this section. <br/> 

1. Player Height: 56 Quake units, Player Width: 32 Quake units
2. Doorway Width: 96 Quake units
3. Standard Cover Height: 64 Quake units, Standard Cover Width: 96 Quake units
4. Standard Jump Height: 40 Quake units
5. Maximum Ramp Angle: 26°
6. The Big Top Standard size: 900 Quake unit Width, 760 Quake unit Height. 
7. Players Speed: 64 Quake units per second. <br/>

# Speed, Size, and Range <br/>

**Speed:** This is to test the speed of the roller coaster I'll make in Quake for the Carnival. The reasoning for this test is to measure the difficulty of the roller coaster ramming at the player. The conclusion of the result resulted in having the train set to 200 speed. Because damage can only be inflicted by being crushed. Therefore the rollercoaster will only be a nuisance if the player has to wait for it to pass slowly nor it'll feel any threatening. However, the player is still faster than the roller coaster. <br/>
 
![Roller Cosster](https://user-images.githubusercontent.com/91509500/203185712-94238244-2929-4224-a067-9eb4bd3e2bec.png) <br/>

**Size:** The width of a chamber is 64 Quake units and there will be a point where the player is stuck in a room and needs to defeat them both to escape. However, because they are powerful. I made sure to have cover and narrow pathways that the chamber is not able to pass through. Not to mention get a demo for the arena. Of course, it'll not be an official layout. The Shambler is also 96 Qkae units tall So I may add a cover that has a whole that only the player can fit through.<br/>
![Shambler Metric units](https://user-images.githubusercontent.com/91509500/203188502-5436cc3a-f450-4233-988f-02b6d5aee279.png)<br/>

**Range:** Because I can not make the target move and become a switch. I decided to test the range and determine how difficult it could be for the average player. The result ended up with a max distance of 1520 Quake units. Otherwise, the difficulty will slow down the flow of the game's pace. The game was meant to be fun and short not frustrating.<br/>
![Range Limint](https://user-images.githubusercontent.com/91509500/203189432-d1f84a3b-a176-460b-8d78-c63dde4dda75.png) <br/>

# Enemies <br/>
This particular test is two simple things see if I can make **Invisible walls** and **Docile enemies** Wish I succeeded. I'll explain how briefly on the process. <br/> <br/>

**Invisible Wall:** I accomplish it by making any wall into a func_wall and giving it a key name "alpha" set to 0.01 this makes the walls transparent. So the players won't kill the enemies behind their cages. Making the scenario unrewarded. Furthermore, so the players can look at the enemies and layout before engaging. Having a plan in mind. <br/>


![Invisible walls TEST](https://user-images.githubusercontent.com/91509500/203190378-837a05eb-974c-44b2-bc3d-f97f88069724.png)

![Invisible walls TEST (2)](https://user-images.githubusercontent.com/91509500/203190390-eef38bb6-8a1b-4ec3-9791-ee618d732d0f.png) <br/>

**Docile enemies:** I accomplished this by giving them a key name "enemy" and setting it to 1. This makes them blind to the player unless they attack it. the enemies shown below are going to be played as customers waiting in line and employees behind the booth. <br/>
![Docile Enemies](https://user-images.githubusercontent.com/91509500/203190798-bbb8a128-7623-432e-b80c-a5166263f9f6.png)
![Docile Enemies(1)](https://user-images.githubusercontent.com/91509500/203191040-c7899bb2-4792-43ea-8204-0a72d72f6e33.png)
