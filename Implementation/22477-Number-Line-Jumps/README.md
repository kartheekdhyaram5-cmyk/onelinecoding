# Number Line Jumps

## Problem

|
Prepare
Algorithms
Implementation
Number Line Jumps

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

You are choreographing a circus show with various animals. For one act, you are given two kangaroos on a number line ready to jump in the positive direction (i.e, toward positive infinity).

The first kangaroo starts at location  and moves at a rate of  meters per jump.

The second kangaroo starts at location  and moves at a rate of  meters per jump.

You have to figure out a way to get both kangaroos at the same location at the same time  as part of the show.  If it is possible, return YES, otherwise return NO.

Example

After one jump, they are both at , (, ), so the answer is YES.

Function Description

Complete the function kangaroo in the editor below.

kangaroo has the following parameter(s):

int x1, int v1: starting position and jump distance for kangaroo 1

int x2, int v2: starting position and jump distance for kangaroo 2

Returns

string: either YES or NO

Input Format

A single line of four space-separated integers denoting the respective values of , , , and .

Constraints

Sample Input 0

0 3 4 2

Sample Output 0

YES

Explanation 0

The two kangaroos jump through the following sequence of locations:

From the image, it is clear that the kangaroos meet at the same location (number  on the number line) after same number of jumps ( jumps), and we print YES.

Sample Input 1

0 2 5 3

Sample Output 1

NO

Explanation 1

The second kangaroo has a starting location that is ahead (further to the right) of the first kangaroo's starting location (i.e., ). Because the second kangaroo moves at a faster rate (meaning ) and is already ahead of the first kangaroo, the first kangaroo will never be able to catch up. Thus, we print NO.

Change Theme

LanguageC++11

23

24

27

25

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

38

39

37

40

22

21

20

19

18

17

16

15

14

13

}
while(true){
if(x1==x2){
x1=x1+v1;
x2=x2+v2;
return "YES";
}
else if(x1<x2){
continue;
}
else {
break;
}
}
}

return "NO";
int main()
return "NO";
if((x1<x2&&v1<v2)||(x1>x2&&v1>v2)){
string kangaroo(int x1, int v1, int x2, int v2) {

*/
*  4. INTEGER v2
*  3. INTEGER x2
*  2. INTEGER v1
*  1. INTEGER x1
* The function accepts following parameters:

'&&' within '||' (fix available)clang(-Wlogical-op-parentheses)

param x1

Type: int

// In kangaroo
int x1

View Problem (Alt+F8)
No quick fixes available

Insert (⏎)

show more (Ctrl+Space)

Line: 37 Col: 16

Test against custom input

You have earned 10.00 points!
You are now 99 points away from the 3rd star for your problem solving badge.

1%101/200

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Loading testcase ...

## Problem Link

[Number Line Jumps](https://www.hackerrank.com/challenges/kangaroo/problem)
