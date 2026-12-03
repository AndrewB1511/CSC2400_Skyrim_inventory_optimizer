# CSC2400_Skyrim_inventory_optimizer
we are creating 3 algorithm's to solve a bounded knapsack issue using data from Skyrim. we are taking in the items name, weight, damage/armor/level, its equipment type (one handed weapon), and the number of copies of items. Our output will be a list of items with the highest possible overall value calculated. 

Andrew Bakely Github repository, Genetic Algorithm.
Erick Ortiz Brute Force
Connor McCooey Dynamic program

Brute Force How does it systematically explore possible solution
Our Brute force algorithm uses recursion to systematically explore every valid inventory combination. The program starts by reading the items from a text file and storing then in a vector. The recursive function foes through each item and considers how many copies can be selected. Equipment can only be selected once, while potions can have up to five copes of each type. The program keeps track of the current inventory weight, total value, and which equipment has already been selected. It also makes sure the inventory follows our restrictions, such as only one weapon, one complete armor set, and an optional shield with a one-handed weapon. Once a valid inventory combination is completed, the program compares its total value with the best result found so far. If the new combination is better, it saves that inventory. This process continues until all valid combinations have been checked, guaranteeing the optimal solution under our restrictions. However, as the number of items increases, the execution time also increases because more combinations must be examined. 

Genetic Algorithm The candidate solution is represented as an individual with genes which carry the values for weight and value. After initialization each individual gets filled with random items then the repair and fill function is called and fixes any individuals that break loadout rules and replaces the bad items with new useable ones. Evolution is done once per generation selecting the top 5% solutions that have the greatest value get passed on to the next generation. Then, a tournament is ran picking 3 random individuals and returning the highest value one this is done twice for both parents. Next, crossover is achieved using uniform crossover both parents have a 50/50 chance of passing on their genes. Each gene has a 2% chance of mutating meaning the amount of that item would be increased. Finally, replace with the new population and track the best performing ones then repeat. 

Dynamic Program What algorithm did you choose, and how does it work on your problem
The algorithm starts by dividing the available items into five groups: hand equipment, armor sets, and three different types of potions. Each group contains the possible legal item selection based on our equipment restrictions. Next, a DP is created to store the highest combat score achievable at each exact weight after processing each group. The algorithm goes through the groups one at a time, combining each possible selection with previously calculated results. If a combination produces a higher score without exceeding the weight limit of 150, the table is updated with that new score. Once all five groups have been processed, the algorithm finds the highest score in the table. Then finally backtracking is used to recover the specific weapons, armor, shield, and potions that produced the optimal result. Dynamic differs to brute force since dynamic stores and then reuses previous calculations instead of examining every complete inventory combination, allowing it to solve larger datasets more efficiently.

Building and running

brute force 
compile command
g++ -O2 -std=c++17 -o Bruteforce Bruteforce.cpp
run command 
./Bruteforce.exe 

genetic algorithm
compile command
g++ -02 -std=c++17 -o genetic_algorithm genetic_algorithm.cpp
run command 
./genetic_algorithm \Data\data_227.txt(or your file here)

dynamic program
compile command 
g++ -std=c++17 -O2 -Wall -Wextra main.cpp item.cpp dynamic.cpp -o skyrim_dp.exe
run command
skyrim_dp.exe data_227.txt(or your file here) 150 100

example input                                                                                   
name,weight,value,category,max_copies                                              
Iron Dagger,2.0,4,one_handed,1                                                      
Iron Sword,9.0,7,one_handed,1                                                       
Steel Sword,10.0,8,one_handed,1                                                     
Elven Sword,13.0,11,one_handed,1                                                    
Glass Sword,14.0,12,one_handed,1                                                    
Orcish War Axe,13.0,10,one_handed,1                                                
Iron Mace,13.0,9,one_handed,1
Steel Greatsword,17.0,17,two_handed,1
Iron Armor Set,46.0,61,armor_set,1
Leather Armor Set,12.0,52,armor_set,1
Steel Armor Set,52.0,72,armor_set,1
Iron Shield,12.0,20,shield,1
Potion of Minor Healing,0.5,1,potion,5
Potion of Plentiful Healing,0.5,16,potion,5
Potion of Ultimate Healing,0.5,40,potion,5

example output
1 x Glass Sword (one_handed, w=14.0, v=12.0)
1 x Steel Armor Set (armor_set, w=52.0, v=72.0)
1 x Iron Shield (shield, w=12.0, v=20.0)
5 x Potion of Minor Healing (potion, w=0.5, v=1.0)
5 x Potion of Plentiful Healing (potion, w=0.5, v=16.0)
5 x Potion of Ultimate Healing (potion, w=0.5, v=40.0)

 
expearimental results
Dynamic Program had the fastest runtime compared to all others while still achieving the optimal result every time. Genetic was overall slower, but during testing seemed to get the correct loadout every time. Brute force quickly grew in time complexity and after dataset 227 was no longer able to give us a result. 

GA
data 310 average time 3.2578
data 234 average time 2.4396
data 227 average time 2.385
data 150 average time 1.5859
data 100 average time 1.0824
data 85 average time .9316
data 60 average time .6761

Dynamic 

data 310 average time 1.568
data 234 average time .974
data 227 average time .9484
data 150 average time .4426
data 100 average time .2049

Brute Force
data 227 average time 1.5246
data 150 average time .4545
data 100 average time .1663
data 85 average time .1022
data 60 average time .039
data 45 average time .019
data 30 average time .007
data 15 average time .001


Generative Ai statement
Genetic Algorithm was created and assisted using Claude sonnet V5.5 helped create the majority of the code.
Claude Sonnet v5.5 was also used in the creation of our time graph. 
OpenAI 
ChatGPT (GPT-6) was used to assist with the creation of organizing Skyrim information into text files using our required format and inventory restrictions. 
