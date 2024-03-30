# Lab 11 - Data Informatics Week 2

# By: Noah Lane
# Summary
The goal of this lab was to further explore coding syntax used by Python. This was done by developing a program that can open a file, for this lab it was Barak Obama's inaugural speech, and count different grammatical components such as lines, words and characters. A for loop was established so that the program could count the desired objects each loop iteration as it split the file into each component. Then a print statement was utilized and displayed the total dynamic values of each component. The structure of this program would also allow for any file to be analyzed and was tested on the limerick file from lab 10. In order to check that the program was functioning as intended another test for counting sentences was used to further understand how python libraries can be set up to process non-character based commands such as complete sentences and distinguish them from prefixes, abbreviations, etc. 

# Test Procedures 
1. Download the Lab 2 binder and data files from the HEC-Spring-2024UK page
2. Complete the tutorial
3. Using the skeleton, write a code that count the number of lines, words and characters in a given text file
```
def PoorMansWordCount(file_name):
    
    fin =open(file_name, "r") # open the given file name for reading only
    
    # initialize three variables to zero for holding the numbers of characters, words, and lines
    
    Nchar = 0
    Nword = 0
    Nlines = 0
    Nsentences = 0
    
    for line in fin:
        Nlines += 1  # Everytime we read a line, we count it ...
        Nsentences += len(line.split('.'))
        Nchar += len(line)         # increment by the length of the line you just read ...
        Nword += len(line.split())  # increment of the length of the list you get by splitting the line on whitespace

    print(f'Number of lines in {file_name} is {Nlines}.')     
    print(f'Number of words in {file_name} is {Nword}.')     
    print(f'Number of characters in {file_name} is {Nchar}.')     
    print(f'Number of sentences in {file_name} is {Nsentences}.')
    return None
``` 

# Conclusion
With the help of Anaconda Assistant, it was explained that Python is able to distinguish objects such as sentences through the use of the Natural Language Toolkit(NLTK). This toolkit as mentioned in the summary consists of code that looks out for proper syntax so that it can distinguish the use of a "." from the end of a sentence. This toolkit also contains code for other sentence structures that allows python to be able to split up a file by sentences, words, characters, lines, etc. This made the lab much simpler as the only commands that needed to be address involved counting the resulting split groups and displaying the total number outside of the for loop. 
