Kevin Botsaris
9/5/2021
SYS-140



https://medium.com/coderscorner/number-systems-decimal-binary-octal-and-hexadecimal-5e567e55ab28 

Number systems are essential to how we interact with each other and the world around us. There are many different number systems, including Base 10, Base 2, Base 8 and Base 16. It is technically possible to make a number system with any number of bases, but this would be impractical. The number “0” is used as a placeholder value in many number systems. 

When building a number system, after using all numbers, you add another digit to the left of the number you had and make the right digit 0. For example, going from 9 to 10. A digit is added, the 1, and the 9 is replaced by a 0. This is the fundamental foundation of a number system. 

In a three digit number, let's take 653 for random example, the leftmost, 6, is 100 times what it says it is. The middle digit, 5, is 10 times what it says it is. 

Binary works differently in the sense that each position is two times bigger than the previous position. Just like in base 10, the right digit is what it means, but the next digit is then 2 times the previous one, the one after that is 4 times, then 8 times and so on. 


https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a

Hexadecimal uses the same 9 digits we use in base 10, but then uses letters to represent 10-15.  Converting hexadecimal to binary, it seems easiest to take each hex value one at a time, converting them to 4 bits, then adding them together for the full binary number. Converting binary to hexadecimal seems like this but backwards, first splitting the binary number into 4 bit groups if it is big enough, then going from there. 

https://medium.com/coderscorner/signed-and-unsigned-numbers-c8cdc54bff87 

The most significant bit is the leftmost bit in a 32 bit word. The least significant bit is the rightmost bit. To represent negative numbers, computers will put a 1 in the most significant bit location to show that it is a negative number. This is the sign bit. When it is 0. The number is positive. 

Zero extension is adding enough 0s to the left of a certain bit number to get it to another, like to get a 16 bit number to a 32 bit number you just add 0s to the 16 bits to the left. It is still the same number, just in 32 bits. You can also use sign extension to convert a negative 16 bit word to a 32 bit word. For example, if I take the decimal number 10, converted to binary it is 1010. Zero extended to 16 bits it is 0000000000001010. If it was -10 instead of 10, the 0s to the left of the 1010 would all change to 1. 

https://www.youtube.com/watch?v=LpuPe81bc2w 

Base 10 uses 10 symbols, 0-9. Digits are added to the left of the current digit as we make bigger numbers. In binary, each new digit instead has a value 2 times more than the one to its right. Alphanumeric characters are used in URL shorteners, essentially having up to 64 digits using letters and capital letters as numbers. This allows for extremely big numbers to be shown in less characters in positional notation. 



