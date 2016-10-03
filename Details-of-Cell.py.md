
If you are a biology student and the professor wants to use my code to do some work, you will use this module almost exclusively! (Yeah!)

Lets start from the beginning. 

## 1.Execution

My code includes the module called Playground. Here is the main idea. Most likely, your professor wants you to do something that is so complex that using command line will not be efficient enough. Therefore you will write down all the codes in the Playground, then execute it with `python python Playground.py` on **Anaconda Prompt**. Playground.py already includes the importLists, so you do not need to worry about details of importing.

## 2.Functions

### 1.initialization.
  First, this is the header of intialization: __init__(self, cellAddress , keywordForCell = None, NCBEboolean = [True, True, True, True], makeitEmpty = False). Wow. This is a lot.


However, you do not have to worry about these multiple parameter most of the times, because I wrote a code in such way that you will use the LEAST amount parameters for complex initialization.


For the most usage, this will satisfy:

`AIIs = Cells(“C:\Singers\AIIs.xml”)` This code is saving all the necessary informations in the object AIIs! You now just need to manipulate the object AIIs to get some good analytic data. 

**%extra**

As you can see there are extra parameters that I did not talk about. Most of them are pre-determined so you do not need to do anything about it, but here are the options you have.


`AIIs = Cells(“C:\Singers\AIIsAndCBs.xml”, “AIIs”)` Sometimes, you will get XMLs with a bunch of cells that are not differentiated into separate files. By using the code above, you are storing only the cells with the name including the word “AIIs”. 


`AIIs = Cells(None, None, [True, True, True, True], True)` Sometimes, you want to build your own cell and therefore make the cell empty and this is the code for it. This will give you a completely blank cell, so you can change the attributes later.  


### 2.Attributes
Attributes are the properties of the cell that you can directly access to!
For the demonstration purpose, lets suppose the xml file below is the input for the code.
~~~~
# AII.xml
<?xml version='1.0' encoding='UTF-8'?>
<things>
	<parameters>    
        <scale x="13.2" y="13.2" z="26"/>
    </parameters>
    <thing colora="1." colorb="-1." colorg="-1." colorr="-1." comment="AII" id="1">
    	<nodes>
    		<node id="1" inMag="1" inVP="1" radius="10" time="0" x="10" y="10" z="10"/>
    		<node id="2" inMag="1" inVP="1" radius="10" time="0" x="20" y="20" z="20"/>
    		<node id="3" inMag="1" inVP="1" radius="10" time="0" x="30" y="30" z="30"/>
    	</nodes>
    	<edges>
    		<edge source="1" target="2"/>
    		<edge source="2" target="3"/>
    	</edges>
    </thing>
    <comments>
    	<comment content="ex1" node="1"/>
    	<comment content="ex2" node="2"/>    
    </comments>
    <branchpoints/>
</things>

~~~~


For example, you can look into the Nodes of the cell by 
~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.Nodes
~~~~

There are total 9 atrributes and here is the list of them.
 
* Nodes

This stores the information of Nodes in each Cell in the format of {cell_name: [ [z,y,x,id, CellName]  ]}

For example, `AIIs.Nodes` will yield `{"AII" : [ [ 132 , 132 , 260 , 1 , “AII” ] , [ 264 , 264 , 520 , 2 , “AII”  ] , [396 , 396 , 780 , 3 , "AII"] ]}`

Note that every coordinate is scaled already.


* Edges

Again, you can easily access this attribute by `AIIs.Edges`. This will yield in the format of { cell_name : [ [ target_ID , source_ID ] } }. For example `AIIs.Edges` will yield `{“AII” :  [ [ 2 , 1 ] , [ 3 , 1 ] ] }`.


* Comments

This will yield in the format of { cell_name: [ [  z y x ID cell_name comment  ] ] }. For example, `AIIs.Comments` will yield `{ “AII” : [ [ 132 , 132 , 260 , 1 , “AII” , ex1 ] , [ 264 , 264 , 520 , 2 , “AII”, ex2 ] }`


* Branches

This will yield in the format of { cell_name: [ [  z y x ID cell_name branchpoint  ] ] }. For example, `AIIs.Branches` will yield `{}`, since there is no branch in the XML file.


* Names

This will extract all the names of the cell. This will yield in the format of [ cell_name ]. For example, `AIIs.Names` will yield `[ “AII” ]`.


* Scale

This will extract the scale factor that was used to scale the nodes and comments. This will yield in the format of [z_scale y_scale x_scale ]. For example, `AIIs.scale` will yield `[26 , 13.2 , 13.2]`.


**% extra**

Beyond that we have attributes called Parameter, which stores the information of the exact Parameter of XML in format of LXML structure.


### Raw Data Extraction

Sometimes, you will need some modified version of the attributes. This functions will offer some of the functionalities that you may need.

First of all, these are the functions that will spew out all the elements in [ element ] format.

**Flatifier**

* allNodesExtract(self, sortIndex = 2)

This one returns all the nodes in the cell in a list. The sortindex is defaulted to 2, meaning it will sort by x. Since all the nodes are formatted [z y x id cellname], if you want to sort it by ID, you just have to plug in 3 (List starts from 0).

For example
~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.allNodesExtract()
print AIIs.allNodesExtract(3)
~~~~

will yield `[ [ 132 , 132 , 260 , 1 , “AII” ] , [ 264 , 264 , 520 , 2 , “AII”  ] , [396 , 396 , 780 , 3 , "AII"]` and

 `[ [ 132 , 132 , 260 , 1 , “AII” ] , [ 264 , 264 , 520 , 2 , “AII”  ] , [396 , 396 , 780 , 3 , "AII"]` ( IDs are sorted in increasing order).

* allEdgeExtract(self)

This function returns all the edges in the cell in a list. For example, 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.allEdgesExtract()
~~~~
will yield `[ [ 2 , 1 ] , [ 3 , 1 ] ]`.

* allCommentExtracted(self)

This function returns all the Comments in the cell in a list. For example, 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.allCommentExtracted()
~~~~
will yield `[ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] , [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ]`.


* allBranchExtracted(self)

This function returns all the Comments in the cell in a list. For example, 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.allBranchExtracted()
~~~~
will yield `[]`, since there is no branch in the example  :/ .


Second, these are the functions that gives you modified versions of raw data.

**Data Exracter**


* allEdgeNodesExtract(self, sortIndex)

This function returns all the source of edges in node list form aka `[[z y x id cell_name]]`. Also, you are required to plug in sort index. If you do not know what sortIndex is, look up allNodesExtract .

For example,
~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.allEdgeNodesExtract(3)
~~~~

will yield `[ [ 132 , 132 , 260 , 1 , “AII” ] , [ 264 , 264 , 520 , 2 , “AII”  ] ]`

* commentWithKeywordExtract(self, *args):

This will yield every commented node with comment matching with *args in list node aka `[[z y x id cell_name]]`. 
For example, 
~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.commentWithKeyWordExtract("ex")
print AIIs.commentWithKeyWordExtract("ex1")
print AIIs.commentWithKeyWordExtract("ex1")
print AIIs.commentWithKeyWordExtract("ex1", "ex2")
~~~~

each will yield
~~~~
[ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] , [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ]
[ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] ]
[ [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ]
[ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] , [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ]
~~~~
If you put no argument, this will yield empty list!


* commentWithKeywordExtractDict(self, key1)

This function will yield comments that include key1 in form of `{ cellname: [  [z y x id cellname comment  ] ] }`.
Also, key1 can be either a list of keywords or just a single keyword! 

For example, 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
print AIIs.commentWithKeyWordExtract("ex")
print AIIs.commentWithKeyWordExtract("ex1")
print AIIs.commentWithKeyWordExtract(["ex1", "ex2"])
~~~~

each will yield
~~~~
{ AII : [ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] , [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ] }
{ AII : [ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] ] }
{ AII : [ [ 132 , 132 , 260 , 1 , “AII”, "ex1" ] , [ 264 , 264 , 520 , 2 , “AII”, "ex2"  ] ] }
~~~~



Third, these functions will convert the cell itself into other objects or print outputs!

**Printer**


* toXML(self, filename)

This will print out XML file of the current cell object at filename.

for example, 
~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
AIIs.toXML("where.xml")
AIIs.toXML("c:/Linux/newAII.xml")
~~~~

This code will print out XML file where.xml at the location where the source is saved and newAII.xml at c:/Linux. The point is you may want to put some designated address before name!


* toVTK(self, fileLoc,  commentonlyToo = True, keyForComment = None, Commentcolor = "0.00000")

This will print out VTK file of the current cell object at the fileLoc (You must provide one for now). This will spew out all the cell in the cells object! For example, if you have 30 AIIs cells in one cell object, executing this function will create 30 vtk files at fileLoc.

Also, you can choose whether you want to print out a set of comment in VTK form by setting commentonlyToo = False. Then you can choose which comment you want by setting keyForComment. This can be either a string or a list of strings. Commentcolor option gives you what color the vtk should be on paraview. It should be in format of 0. followed by 6 digits. Here is the example of the code.


~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
AIIs.toVTK("c:/Linux")
AIIs.toVTK("c:/Linux", True, ["ex2"])
~~~~

This will generate AII.vtk, AII_["ex2"].vtk in c:/Linux.


* toManyCells(self, NCBEboolean = [True, True, True, True])

Sometimes, you want to play with each individual cell. This function will turn a big cell into a Cells object with only 1 cell. For example, if cell1 has info about AIIa and AIIb, `k = cell1.toManyCells()` will result in 
~~~~
k = {AIIa: Cells_object(AIIa), AIIb: Cells_object(AIIb)}
~~~~

Now, k[AIIa] is an individual cell! 



fourth, these functions will give you analytic data of the raw data! 

**Analyzer**


* toConvexHull(self, Nodes = True, keyword = None, printCSV = False, saveLocation = None)

You do not know what a convex hull is? Go to [here](https://en.wikipedia.org/wiki/Convex_hull).

This function gives you vertices of the 2-D convex hull (y-z view) in format of {cell_name: convex_hull object}. You can look up about convex_hull in this [link](http://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.ConvexHull.html). 

Nodes option gives you whether you want to find the convex hull of Nodes or Comments. Also, keyword choice gives you option of which commented nodes you want to find the convex hull of. This function utilizes comentwithKeywordExtractDict, so it takes either a string or a list of strings! printCSV option gives you whether to save CSV files of convex hull in saveLocation. If saveLocation is not given, it may throw errors.

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
AIIs.toConvexHull() # {AII: convexHullObject_of_Nodes}
AIIs.toConvexHull( False, "ex1") # {AII: convexHullObject_of_comments_with_keyword-'ex1'}
AIIs.toConvexHull( False, ["ex1"] , True, "c:/Linux") # Will save the csv file AII_["ex1"].csv at c:/Linux
~~~~


* toPolygon(self, Nodes = True, keyword = None)

This function gives you 2-D convex hull (y-z view) in format of {cell_name: Polygon object}. You can look up about Polygon in this [link](http://toblerity.org/shapely/manual.html). 

Nodes option gives you whether you want to find the convex hull of Nodes or Comments. Also, keyword choice gives you option of which commented nodes you want to find the convex hull of. This function utilizes comentwithKeywordExtractDict, so it takes either a string or a list of strings! The advantage of using this function over toConvexHull is that Polygon object enables you to do more complex geometrical computation. This is clearly demonstrated in toArea function below. 

~~~~
AIIs = Cells(“C:\Singers\AIIs.xml”) 
AIIs.toConvexHull() # {AII: PolygonObject_of_Nodes}
AIIs.toConvexHull( False, "ex1") # {AII: PolygonObject_of_comments_with_keyword-'ex1'}
~~~~


* toAreagon(self, Nodes = True, keyword = None)

This function gives you area of 2-D convex hull (y-z view) in format of {cell_name: area}. 

Nodes option gives you whether you want to find the convex hull of Nodes or Comments. Also, keyword choice gives you option of which commented nodes you want to find the convex hull of. This function utilizes comentwithKeywordExtractDict, so it takes either a string or a list of strings!

~~~~
The example AII.xml is faulty to run this code. 
~~~~




In order to use the functionalities more effectively, changing the cell's data is necessary.

**Modifier**


* changeCoordinate(self, coordinateCoefficient):

coordinateCoefficient takes the form of [zCoc, yCor, xCor]. This essentially rotates the entire coordinate of the objects from z axis [1, 0, 0] to [ zCor, yCor, xCor]. For example, `changeCoordinate([0, 1, 0])` rotates the cells so that y and z axis are flipped. NOTE, every property is unchanged! it is just a simple rotation. 


* normalizeX(self, botPlaneCell, topPlaneCell, zeroToOne)


