
If you are a biology student and the professor wants to use my code to do some work, you will use this module almost exclusively! (Yeah!)

Lets start from the beginning. 

## 1.Execution

My code includes the module called Playground. Here is the main idea. Most likely, your professor wants you to do something that is so complex that using command line will not be efficient enough. Therefore you will write down all the codes in the Playground, then execute it with `python python Playground.py` on **Anaconda Prompt**. Playground.py already includes the importLists, so you do not need to worry about details of importing.

## 2.Functions

###. 1.initialization.
  First, this is the header of intialization: __init__(self, cellAddress , keywordForCell = None, NCBEboolean = [True, True, True, True], makeitEmpty = False). Wow. This is a lot.


However, you do not have to worry about these multiple parameter most of the times, because I wrote a code in such way that you will use the LEAST amount parameters for complex initialization.


For the most usage, this will satisfy:

`AIIs = Cells(“C:\Singers\AIIs.xml”)` This code is saving all the necessary informations in the object AIIs! You now just need to manipulate the object AIIs to get some good analytic data. 

**%extra**

As you can see there are extra parameters that I did not talk about. Most of them are pre-determined so you do not need to do anything about it, but here are the options you have.


`AIIs = Cells(“C:\Singers\AIIsAndCBs.xml”, “AIIs”)` Sometimes, you will get XMLs with a bunch of cells that are not differentiated into separate files. By using the code above, you are storing only the cells with the name including the word “AIIs”. 


`AIIs = Cells(None, None, [True, True, True, True], True)` Sometimes, you want to build your own cell and therefore make the cell empty and this is the code for it. This will give you a completely blank cell, so you can change the attributes later.  


### Attributes.
Attributes are the properties of the cell that you can directly access to!

For example, you can look into the Nodes of the cell by 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
    print AIIs.Cells
~~~~
