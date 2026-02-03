# AIM: Study of Sets in Python

# THEORY:
A set in Python is an unordered collection of unique elements.
Items do not have a defined order and cannot be accessed by an index.
Set cannont contain duplicate entries.
In a Set True and 1 are considered as one element.
Once a set it created its elements cannot be modified but elements can be added or removed.
A frozenset - unlike set, elements cannot be added or removed from frozenset.

# ALGORITHM:

Operations on Set-
 1. Start
 2. Initialize set:
     A = {1, 2, 3, 4}, B = {3, 4, 5, 6}
 3. Find the Union of sets A and B:  Union = A | B
 4. Find the Intersection of sets A and B:  Intersection = A & B
 5. Find the Difference of sets A and B:  Difference = A − B
 6. Find the Symmetric Difference of sets A and B:  Symmetric Difference = A ^ B
 7. Display the results of all set operations.
 9. Stop

Problem Statement 1:A College event has a list of students who registered multiple time by mistake. Write a program using set to stote participant Names and display only unique participants-
 1. Start
 2. Create a list Name containing participant names (may include duplicates).
 3. Convert the list Name into a set using the set() function.
 4. tore the result in a variable Unique_Name.
 5. Display the elements of Unique_Name.
 6. Stop

Problem Statement 2:Three Students choose elective subjects. Find the common subjects chosen by all students using set operation-
 1. Start
 2. Create three sets:
    ST_A for subjects chosen by Student A,
    ST_B for subjects chosen by Student B,
    ST_C for subjects chosen by Student C
 3. Use the intersection (&) operator to find subjects common to all three sets.
 4. Store or directly print the result of ST_A & ST_B & ST_C.
 5. Display the common subject(s).
 6. Stop

Problem Statement 3: One set contains students in the cricket club another in the Football Club. Find students who are:   1. In both clubs 2. In only one club-
 1. Start
 2. Define sets: cricket_club={"A","B","D","C","E"}, football_club={"C","E","F","G","I"}
 3. Compute students in both clubs using intersection (cricket_club & football_club)
 4. Compute students in only one club using symmetric difference (cricket_club ^ football_club)
 5. display the results.
 6. Stop

Problem Statement 4: Give a set of all students and a set of present students, find the absent students.
 1. Start
 2. Define set All_Students={"A","B","C","D","E","F","G","H"}, Present_Students={"A","B","C","D","E"}
 3. Find absent students using set difference (Absent_Students = All_Students − Present_Students)
 4. Display the Absent Students
 5. Stop

Problem Statement 5: Remove Invalid Entries. A set contains valid course codes. Remove a discontinued course code from the set-
 1. Start
 2. Define set course_codes={"CS101","CS102","CS103","CS104","CS105"}
 3. Remove the discontinued course code using discard("CS103")
 4. Display the updated set of course codes
 5. Stop
