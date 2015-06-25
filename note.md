The difference in the two output is the following:
with the wc -l /etc/passwd, the output is number followed by the /etc/passwd file; but with the 
cat /etc/passwd | wc -l, the output is only the number that get to print to the screen.
An example with the wc -l /etc/passwd prints 
                             44 /etc/passwd

And a example with cat /etc/passwd | wc -l prints
                                    44

So therefore the difference in the two is that, one print the amount of numbers and then follow with the /etc/passwd file and the other only prints the numbers. 