
In C# Array are fixed size, so once we defined it we cant change it size.
In C# There are two types of array They are Jagged Array and Rectangular Array.

# Jagged Array
  Jagged Array means at top level single dimensional of n element array

` var jaggedArray = new int[3][];`
 `jaggedArray[0] = new int[3]; //here we are specifying another array`
 `jaggedArray[1] = new int[4]; //here we are specifying another array`

## Accessing Element
  `var jaggedElement = jaggedArray[0][1]`


 # Rectangular array
  Rectangular three dimensional array.

 `var recArray = new int[3,3]{{1,2,3},{1,2,3},{1,2,3}}`
 
## Accessing Element
  `var element = recArrary[0,1]`