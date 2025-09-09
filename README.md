# vowels-and-consonants
LEX Program to Identify Vowels and Consonants
Description

This LEX program is designed to check whether the given input character is a vowel or a consonant.

In the English alphabet:

Vowels are the letters that represent open sounds: a, e, i, o, u (both uppercase and lowercase).

Consonants are the remaining alphabet letters (b–z except vowels), which represent sounds produced with partial or complete closure of the vocal tract.

The program reads input characters one by one and classifies them as either vowel or consonant. If the character is not an alphabet (like digits or special symbols), it can be reported as not an alphabet.

Working of the Program

Definition Section

A pattern vowel is defined to match all vowels (a, e, i, o, u, A, E, I, O, U).

Another pattern consonant is defined to match all alphabetic characters except vowels.

Rules Section

If the input matches the vowel pattern → print:
<char> is a vowel

If the input matches the consonant pattern → print:
<char> is a consonant

If the input does not belong to the alphabet → print:
<char> is not an alphabet

Sample Input
a  
B  
e  
1  
x

Sample Output
a is a vowel  
B is a consonant  
e is a vowel  
1 is not an alphabet  
x is a consonant
