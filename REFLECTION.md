Reflection Questions

1. The [] trap. indexOf uses count and at. Say someone changed it to return index [name];.
What would your program do when a user types a name that is not in the network? Be specific
about what happens to index
- If it were to be changes to return just name instead of specfic index of name then it a "name" that is not in the network would just be added into index automatically with a default value of 0 BUT the actual program itself wouldnt be able to find it
I think!
2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network.
Which one does your program print? Explain why, using what you know about addEdge and
BFS.
- mine prints Kai, luz, milo, and nia since I made it so when the edges are added in addEdge that the new neighbors are added to the front of each friendship list which in this case made it kai connected to jade then added lux after which makes kai's list
start at kai, luz, milo, then nia. BFS goes to milo first and then nia via luz though which then makes the list kai, luz, milo, nia, and no jade.
3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network
where DFS would print a longer path.
- it uses bfs instead of dfs because the degrees of separation is looking short the shortest/"bestest" path 1st try vrs dfs could find a longer path first (im pretty sure!)
in a network, dfs could print a longer path if it goes a to b to c to d vrs a going to b first if it doesnt discover c but if dfs does then it would print a b c d which isnt the shortes.
4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation?
Your load looks up two names in index for every FRIENDS line. With P people and F friend-
ships, what is the Big O of load on average? What would it be if every name landed in the
same bucket?
- its O(V + E) since v is the number of people in this case and e being number of friendships add adding togetehr but for loading then/load then it would be O(P + F) P being people its loading and 
F being the friendships those peopels has with an average of O(1) to look for the names. If every name landed in the same bucket i think it would multiply instead of adding because each name when grabbed/lookedup is then O(P) WHILE all the friendships are being loaded making it O(PF)?
5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is
the same about them, and what is different? Why is adj sized to capacity and not to the
number of friendships?
- theyre technically both nodes BUT for pa2 the scene was pointing to a child scene but in this program adj is pointing to the first person/node in a persons friendship list (if there is) then 
going to the next and so on as did scene until there were none left which makes them both double pointers like the question topic started with kind of.
adj to me is sized to capacity and nut friendships because if im thinking about it like a hash map table vertex node things then each person has their own list of the friendships they have inside of them seperate from the list of all the people!
6. Your network. Describe your network in two or three sentences. Run all three questions
on it. What did the program tell you that you did not expect?
- I decided to make my network based off the current show ive been binge watching as comfort because I already finished rewatching legend of korra and the new avatar show(seven havens) and the new avatar movie! BUT all this to say I couldnt name enough people in the avatar series so I went with the vampire diaries
that ive been binge watching with my roommate recently! for the first question aka the degrees of separation i inserted Elena and Stefan which returned a degree separation of 1 and path giving Elena to Stefan.
For the 2nd question aka the friend suggestion I chose Stefan which gave me a friend suggestions of Damon, Bonnie, and Matt all having 1 mutual!
For the friend groups in option 3 it returned: Group 1 (10): Elena, Stefan, Damon, Bonnie, Caroline, Matt, Tyler, Alaric, Jeremy, Vicki
and Group 2 (8): Klaus, Rebekah, Elijah, Katherine, Kai, Jo, Enzo, Lexi.

HASH REPORT

for the sample text hash report:
Choose: 5
Names: 17
Buckets: 23
Load factor: 0.73913
Bucket 0: ## Ava Eli
Bucket 1: # Dani
Bucket 5: # Jade
Bucket 6: # Ivan
Bucket 7: # Milo
Bucket 8: # Priya
Bucket 9: # Luz
Bucket 11: ## Cruz Kai
Bucket 15: ### Ben Fatima Gus
Bucket 17: # Nia
Bucket 18: # Quinn
Bucket 21: ## Hana Omar
Longest chain: 3

for my network:
Choose: 5
Names: 18
Buckets: 23
Load factor: 0.782609
Bucket 0: ## Klaus Lexi
Bucket 1: # Damon
Bucket 2: # Elijah
Bucket 7: #### Elena Tyler Alaric Katherine
Bucket 8: ## Bonnie Jeremy
Bucket 11: # Kai
Bucket 12: ## Matt Vicki
Bucket 15: # Enzo
Bucket 16: ### Caroline Rebekah Jo
Bucket 20: # Stefan
Longest chain: 4

After adding 2 I still got buckets 23.
Adding 4 new still 23.
Adding 3 more making total 7 now have buckets of 47!

After adding a total of 7 new peoples the buckets increased from 23 to 47 and changed the load factor from 0.782609 to 0.531915.
If I had to guess what happened Id say that the more names that were added the more fuller the table was becoming forcing the program to expand the amount of buckets however it
did lower the load factor time which would make me think that the program itself "rehased" the entire map to make it bigger for a faster intake of the names and thus making a quicker load factor?