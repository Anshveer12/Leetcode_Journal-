# 1768. Merge Strings Alternatively

Difficulty: Easy\

Link: [https://leetcode.com/problems/merge-strings-alternately/submissions/2094719602/?envType=study-plan-v2&envId=leetcode-75\\](https://leetcode.com/problems/merge-strings-alternately/submissions/2094719602/?envType=study-plan-v2&envId=leetcode-75\){.uri}

Topic: Array / String\

# The Problem

We are given two strings, **word1** and **word2**.\

The task given is to merge these two strings by taking characters alternatively, starting with word 1.\

Take the 1st character from word1.\
Then the 1st character from word2.\
Then the 2nd character from word1.\
Then the 2nd character from word2.\
… and so on\

If one string is longer than the other, simply append the remaining characters of the longer string at the end of the result.\

# Example 1:

word1 = "abc", word2 = "pqr"\
Result = "apbqcr"\

# Example 2:

word1 = "ab", word2 = "pqrs"\
Result = "apbqrs"\

# Example 3:

word1 = "abcd"\
word2 = "pq"\
Result = "apbqcd"\

# Key Points

1.  Always start with word1.\
2.  Characters are taken one by one in alternating fashion.\
3.  The leftover characters of the longer string are just appended as-is.\
4.  Both strings contain only lowercase English letters.\
5.  Length of each string is between 1 and 100.\

# Goal

Write a function that takes two strings and returns the merged string according to the rules above.\

# Approach

## The Core Idea

We need to build a new string by picking characters alternatively from **word1** and **word2**, always starting with word1. When one string finishes, we simply append whatever is left of the other string.\

## Step By Step Logic

1.  Create an empty list to store the characters.\
2.  Find the length of the shorter string:\
    min_len = min(len(word1), len(word2))\
3.  Loop through the common length and add characters alternatively:\
    for i in range(min_len):\
    result.append(word1[i])\
    result.append(word2[i])\
4.  Append the remaining characters of the longer string:\
    result.append(word1[min_len:])\
    result.append(word2[min_len:])\
5.  Join the list into a string and return it:\
    return "".join(result)\

# Time and Space Complexity:

Time Complexity : O(n + m) where "n" is the length of word1 and "m" is the length of word2.\
Space Complexity: O(n + m).\
