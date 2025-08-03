## This Python script helps sort 100 students in the Federal University of Jos  into three groups based on their scores

#### Step-by-Step
    1. Start with a list of 100 students as provided; Each student is stored as a dictionary with:
	- id: a unique number
	- name: the student’s name
	- score: a number from 0 to 100
   2.  Create 3 empty baskets (Python lists):
	- High Performers: scores ≥ 70
	- Average Performers: scores 50–69
	- Low Performers: scores < 50
   3. Loop through all students using a for loop
	- The code looks at each student one at a time.
   4. Check the score and classify:
	- If score >= 70 → add to High Performers
	- If 50 <= score < 70 → add to Average Performers
	- If score < 50 → add to Low Performers
   5. Format each student’s data like this:
	{student_id: (name, score)}   <a dictionary with the student_id as key while the name and score is a tuple> 

   6. Add the student to the correct group. Their record goes into the matching list.
   7. Print a summary report:
	- Total number of students in each category
	- Full list of student records in each group

##### Output from Data Set
Summary Report:
<High Performers: 36
Average Performers: 24
Low Performers: 40>

###### All High Performers:
[{2: ('Student2', 86)}, {8: ('Student8', 85)}, {11: ('Student11', 75)}, ...]

###### All Average  Performers:
[{1: ('Student1', 68)}, {4: ('Student4', 60)}, {9: ('Student9', 53)}, ...]

##### All Poor Performers:
[{3: ('Student3', 44)}, {5: ('Student5', 1)}, {6: ('Student6', 25)}, ...]
