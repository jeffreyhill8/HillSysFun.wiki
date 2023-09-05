**Number Systems!**

There are multiple different number systems, base 10 which is what we are most used to representing numbers using 10 digits, there is binary which is a number system representing any numbers using only 2 digits which are 0 and 1, there is base 8 or Octal number system which uses 8 digits or 0 to 7 and finally there is hexadecimal or base 16 which contains both 10 digits as well as 6 characters to make up its number system. Throughout all systems zero is one an important digit to them all acting mainly as a place holder value. 

For Base 10 numbering system after you reach 9 you move a 1 to the left each point to the left you go will be 10 times more then the point before it, with a base 2 system you can only use 1s and 0s but you can still do it nearly the same way as base 10 however for each space you move left you will be multiplying by 2 instead of by 10. You can follow this pattern down for all the numbering systems including Octal and Hexadecimal as well, for Octal since it uses a base 8 system once you get to 7 it turns into 10 and for hexadecimal it consists of 10 digits and 6 symbols so after you get to 9 it goes to a and once you get to f it goes to 11. All number systems hold the same pattern it just slightly varies depending on what system you are currently using. "Computer _word_ is a unit of data with a defined bit length that a CPU can process at one go". This being said many computers have been transferring from a 32 bit word size all the way to a 64 bit word size. If you wanted to represent something small like 10111011 in a 32 bit word it would look like (Most significant bit -> 0000 0000 0000 0000 0000 0000 1011 1011 <- Least significant bit). With a 32 bit word you can represent 4,294,967,295 different numbers. 

**Binary to Hexadecimal conversions -** \
When converting binary to decimal break the binary into groups of 4 digits each, if it does not break up evenly apply 0s to the front of the outlier, and then convert those groups of 4 binary digits into hexadecimal format 

"1001101110011110110101 

0010   0110   1110   0111   1011   0101   Binary 

   2      6      E      7      B      5   Hexadecimal" 

Caps do not matter for Hexadecimal 

For negative numbers most computers end up using two complement encoding, with the most significant bit having a negative weight. This basically means that for all negative numbers there will be a 1 in the spot of the most significant bit or the far left bit. This being said when there is a 0 in the most significant bit the number is positive however when there is a 1 it would mean the number is negative. 

"sign bit = Most significant bit" 

**Ex -** 

**Base 10** \
0 - 1 - 2 - 3 - 4 - 5 - 6 - 7 - 8 - 9 - 10

**Base 2 (Binary)** \
0000 - 0001 - 0010 - 0011 - 0100 - 0101 - 0110 - 0111 - 1000 - 1001 - 1010

**Base 8 (Octal)** \
0 - 1 - 2 - 3 - 4 - 5 - 6 - 7 - 10 - 11 - 12 

**Base 16 (Hexadecimal)** \
0 - 1 - 2 - 3 - 4 - 5 - 6 - 7 - 8 - 9 - a - b