We used the Skyrim wiki and chat gpt v GPT6 to parse through the wiki and grab categories damage/ armor value and the weight of each item 
we used level for potions value instead of restore power because later potions would restore 999999 and so results would be very skewed. 
Data set 310 contains dlc items as well and thus generates a slightly stronger load-out. 

We saw no change in correctness through all algorithms the only minor things that did occur is certain weapons being swapped out for others like mace of molag bol over deadric or ebony 
,however the damage and weight were the same so not correct or incorrect technically. 

We limited brute force to the 227 data set because in testing even the 234 set didn't want to run in good speed. Genetic algorithm ran through 500 generations with no early stop implemented 
however with that early stop I feel a faster time could be achieved. 

Each algorithm was ran 10 times on the same set and averaged of each time was taken to get the fastest algorithm. 
