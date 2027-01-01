# Grading Students

## Problem

|
Prepare
Algorithms
Implementation
Grading Students

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

HackerLand University has the following grading policy:

Every student receives a  in the inclusive range from  to .

Any  less than  is a failing grade.

Sam is a professor at the university and likes to round each student's  according to these rules:

If the difference between the  and the next multiple of  is less than , round  up to the next multiple of .

If the value of  is less than , no rounding occurs as the result will still be a failing grade.

Examples

round to  (85 - 84 is less than 3)

do not round (result is less than 38)

do not round (60 - 57 is 3 or higher)

Given the initial value of  for each of Sam's  students, write code to automate the rounding process.

Function Description

Complete the function  with the following parameter(s):

: the grades before rounding

Returns

: the grades after rounding

Input Format

The first line contains a single integer, , the number of students.

Each line  of the  subsequent lines contains a single integer, .

Constraints

Sample Input 0

4
73
67
38
33

Sample Output 0

75
67
40
33

Explanation 0

Student  received a , and the next multiple of  from  is . Since , the student's grade is rounded to .

Student  received a , and the next multiple of  from  is . Since , the grade will not be modified and the student's final grade is .

Student  received a , and the next multiple of  from  is . Since , the student's grade will be rounded to .

Student  received a grade below , so the grade will not be modified and the student's final grade is .

Change Theme

LanguageC++11

15

18

27

22

25

16

19

20

21

17

23

24

26

28

29

30

31

32

33

34

35

36

37

38

39

40

41

42

vector<int> gradingStudents(vector<int> grades) {
for(int i=0;i<grades.size();i++){
}
else{
}
int round=0;
if(grades[i]<38||(grades[i]%5)<3){
temp.push_back(grades[i]);
}
vector<int> temp;
temp.push_back(grades[i]+(5-grades[i]%5));
}
return temp;

int main()
{
ofstream fout(getenv("OUTPUT_PATH"));

string grades_count_temp;
getline(cin, grades_count_temp);

int grades_count = stoi(ltrim(rtrim(grades_count_temp)));

vector<int> grades(grades_count);

for (int i = 0; i < grades_count; i++) {
string grades_item_temp;
getline(cin, grades_item_temp);

15

vector<int> gradingStudents(vector<int> grades) {

Use of undeclared identifier 'grader'; did you mean 'grades'? (fix available)clang(undeclared_var_use_suggest)Solution.cpp(15, 41): 'grades' declared here

param grades

Type: vector<int>

// In gradingStudents
vector<int> grades

View Problem (Alt+F8)
No quick fixes available

Insert (⏎)

show more (Ctrl+Space)

1/2

push_back(value_type &&x) -> void

Line: 23 Col: 47

Test against custom input

You have earned 10.00 points!
You are now 89 points away from the 3rd star for your problem solving badge.

11%111/200

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Input (stdin)
4

73

67

38

33

Expected Output
75

67

40

33

## Problem Link

[Grading Students](https://www.hackerrank.com/challenges/grading/problem)
