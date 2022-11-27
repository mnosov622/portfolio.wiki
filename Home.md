# Suggestions for part B:

1) Improve the performance of the numRecords() function. Function goes through all the elements and counts the number of occupied tables. 

Poor thing is that it takes O(n) time to process, when looping through all elements and reaching the end of the table. 

**Improvement** 

To make the execution time less, a new class member called numRecords could be introduced. It will increment each time a new record is added, and decrements when one is removed. 

Now the function will take O(1) time to process.

2) 

3) 