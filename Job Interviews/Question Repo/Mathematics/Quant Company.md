---
tags:
  - ds-foundations
  - interview-prep
---

Below is a list of asymptotic complexities of eight functions, each with input of length N:
A.      O(N^3)
B.      O(Log(N))
C.      O(Sqrt(N))
D.      O(N * log(N))
E.      O(2^N)
F.      O(N^N)
G.      O(N!)
H.      O(Log(Log(N)))
Sort the functions by order of growth, with slower-growing functions first. Your solution should be a sequence of letters corresponding to the functions above. For example, "BACFDEHG".

---

You can two n-dimensional vectors X and Y of length a1 and a2 correspondently. Angle between them is 800. Denote by |v| the Euclidian norm of the vector v. Which of the statements is sufficient to imply that |v-u| < C?

A. C > max(a1 , a2) * 1.1
B. C^2 >= a1^2+a2^2
C. C > 2 (1/a1 + 1/a2)
D. C > a1 * a2
E. C > sqrt (a1 * a2 )

---

We cut zero-one interval into 3 parts by dealing the 2 separator points uniformly and independently from zero-one interval. What is the probability that the 3 segment can form a triangle?

A. 7/32
B. 9/32
C. 5/8
D. 1/4
E. 15/16
https://www.quora.com/A-rod-is-broken-into-three-parts-what-is-the-probability-that-the-three-parts-can-be-arranged-to-form-a-triangle

---

What is the value of the variable A after running the following program?

A = 0
B = 2
While (B < 30)
    If (B is a prime number) 
        A = A + 81
    End
    B = B + 1
End

---

There two series of 300 real numbers: S1 with sum 1500, and S2 with sum K. A third series S3 is constructed by picking 300 numbers from S1 or S2 at random and multiplying each by 5. A forth series S4 is constructed by picking the remaining 300 numbers of S1 and S2 and multiplying each by 5. What is the average of all elements in S3+S4?

A. K/2 + 750
B. K/30 + 50
C. K/60 + 25
D. K/15 + 100

---

Player A rolls a fair die 2017 times. Player B tosses it 2016 times. For each player, the total number of odd numbers and even numbers that turned up as a result of each roll is tracked. What is the probability that Player A got strictly more odd numbers than Player B?

---

You need to forecast a number that will be drawn from a continuous uniform distribution between 0 and 60. You will be charged 4 dollars for every unit you overestimate (so if the number is 10 and you say 12, then you will be charged 2 * 4 = 8 dollars), and you will be charged 1 dollar for every unit you underestimate. If you forecast correctly, then you will not be charged at all. What number should you forecast to minimize your expected cost?

---

The population of fungi changes every minute by 5% up or down with the same likelihood. The expected population size after 60 minutes is:

---

Miner in a cave with three different paths. First one leads for 2h to exit, second - 5 hours to start and third - 7 hours to start. Assuming miner does not know, which path was taken last time, how much time needed to escape the cave?

---

Mark a point randomly inside a circle of radius 1 meter. Let D1 be the distance from the point to the center of the circle, and D2 be the distance from the point to the circle-line. Let D = min(D1,D2). Observe the distribution of D, what is the median value of D (in cm)?

--- 

Two ferries at the same time on opposite sides of a river move orthogonal to river at constant but different speeds. First meet at 400m from left, second time after the turn and 300m from the right side. How wide is the river?

---

When flipped a biased coin has a probability of 0.99 for heads. You get $1 for heads and lose $100 for tails, what is your expected wealth after 35 tosses?

---

First half of a line of length 60 is painted by red. The other half is painted by blue. Two points are chosen, uniformly and independently distributed, on a line of length 60. What is average (expected) distance between them, given that both points are in the same half of the line (same color)?expected) distance between them?

---

There is a glass-tank there are 4 fish and seaweeds. The fish consume oxygen, and the seaweeds supply oxygen. Fish food is available with no restriction. The current seaweeds population can supply enough oxygen for 8192 fish. the fish population quadruples every 62 days, while the seaweeds population only doubles during the same time. Generated oxygen, if not consumed, leaves the water, and cannot be used later. How many days will pass before the fish population reach the seaweeds capacity of the oxygen generation?

---

You can two n-dimensional vectors X and Y of length a1 and a2 correspondently. Angle between them is 800. Denote by |v| the Euclidian norm of the vector v. Which of the statements is sufficient to imply that |v-u| < C?

---
You need to forecast a number that will be drawn from a continuous uniform distribution between 0 and 60. You will be charged 4 dollars for every unit you overestimate (so if the number is 10 and you say 12, then you will be charged 2 * 4 = 8 dollars), and you will be charged 1 dollar for every unit you underestimate. If you forecast correctly, then you will not be charged at all. What number should you forecast to minimize your expected cost?

---

Bob walked for 5 hours. First he followed a horizontal road, then walked up the mountain and finally returned to the starting point using same route. Bob’s speed on horizontal road was 4 km/h, up the mountain 3 km/h, and down the mountain 6 km/h. How many kilometers did Bob walk?

---
Which number is the closest one to the sum of 1/ (p(i)* p(i+1)) over all i=1,2,…, where p(i) is the i-th prime number?

A. 0.2
B. 0.3
C. 0.4
D. 0.5

---
Given the following function definition:

define f(x):
        result = 1
        for i from 1 to x (inclusively):
                result = result + i 
        return result

How many additions will take place while evaluating f(f(f(3)))?

---

How many integers n such that n^n is a perfect square are there in range [100;400] ?

---


Let A be a rectangular parallelepiped with edges of lengths 15, 20, 30. Let B be a tetrahedron on four non-adjacent vertices of A (i.e no two vertices of B share a common edge of A). Compute the volume of B.

---

Let N be the length of an array of real numbers. Select correct statements about quick sort algorithm. Your solution should be a sequence of letters in alphabetical order (e.g., ABCD).

A. Guaranteed (worst-case) time complexity is O(N^2)
B. Guaranteed (worst-case) time complexity is O(N * log(N))
C. Guaranteed (worst-case) time complexity is O(N)
D. Guaranteed (worst-case) time complexity is O(log(N))
E. Expected (average) time complexity is O(N^2)
F. Expected (average) time complexity is O(N * log(N))
G. Expected (average) time complexity is O(N)
H. Expected (average) time complexity is O(log(N))


---

You are given a list of items each having weight w_i and price p_i. You are to select the subset of items with total weight not exceeding W and with maximal possible overall price (each item can be used at most once). For a given table of w_i and p_i, what is the maximal possible total price for W=18?
Item number	w_i	p_i
1	3	10
2	4	12
3	5	18
4	4	19
5	7	20
6	8	19
7	5	12

---

Triangle ABC has sides of length 45, 60, and 75. Place a point D randomly and uniformly inside the triangle. What is the expected value of the sum of perpendicular distances from point D to the triangle's three sides?

---

You have a coin and your prior assumption is that its probability of heads θ is chosen from a uniform distribution on [0,1]. You toss the coin 10 times and get 6 heads. What is your estimate of θ?

A. 7/12
B. 6/11
C. 7/11
D. 6/10
E. Information is insufficient to give an answer.

---

An ant is sitting in a vertex of a right parallelepiped with edges 2, 3, 12. What is the length of the shortest path it can take to the opposite vertex?

---
Assume there are three random variables X,Y,Z. All pairwise correlations are equal: corr(X,Y) = corr(X,Z) = corr(Y,Z) = r. What is the range of possible values of r?

A. [-1,1]
B. (-1,1]
C. [-√3/2,1]
D. (-√3/2,1]
E. [-0.5,1]
F. (-0.5,1]
G. [0,1]
H. (0,1]

---

Suppose Z is a standard normal variable and f(x) is the probability that Z>x (for x>0). Which of the following functions tends to zero as x→∞ at same rate as f (up to a constant multiple)?

A. x^2 * exp(-x^2 /2)
B. x * exp(-x^2 /2)
C. exp(-x^2 /2)
D. exp(-x^2 /2)/x
E. exp(-x^2 /2)/ x^2
F. Neither of the above.

---

You go 1 mile south, 1 mile west, 1 mile north and end up at exactly the same place you started. At how many points could you have started?

A. 0
B. 1
C. 2
D. 3
E. 4
F. Infinity

---

Consider a random permutation of numbers 1,…,31415. Let A be the number of its fixed points (i.e. numbers which are not moved by permutation). Let B be the number of non-fixed points. What is the variance of B-A?

---

You have three fair coins. You repetitively flip all coins together. After each round you remove the coins that show tails. What is the expected number of rounds until you have no coins left to flip?

A. 3
B. 22/7
C. 27/8
D. 35/8
E. 4

---
Suppose that V_1, V_2, V_3 are three linear subspaces in R^6, each of them having dimension 4, and each of their pairwise intersection has dimension 3. What can be the dimension of intersection of them all? (the answer should be a sequence of letters in alphabetical order, e.g. ABCD)

A. 0
B. 1
C. 2
D. 3
E. 4

---

Find a polynomial of degree 3 with leading coefficient 1 and roots equal to the squares of roots of the polynomial z^3 – 2z – 5 (In the answer give the sum of all coefficients of the polynomial, i.e. for z^3 – 2z – 5 this sum would be -6).

---

Two tubes (infinite right circular cylinders) A and B of equal radii 3 cross at the angle 90 degrees (i.e. their axial lines cross at that angle). What is the volume of the intersection of A and B?

---

Taking a British date format of xx/xx/xxxx what is the closest future date to us where all digits are unique and how many days away is that date. No paper, no calculator.

-> 17/06/2345