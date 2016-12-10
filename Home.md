# Welcome to CCEXP Library!
CCEXP is an open source C++ Utility-Library for easy and organized data export/import, of almost any type of data (using C++ templates) to other platforms like MatLab, Octave, Python etc for data analysis or data sharing purposes. Instead of hard-coding your own data I/O snippets in your code when you temporary need it, making it hard to maintain/share, you could take a look at CCEXP; this library can help you to make easily, your sharing data meaningful! CCEXP can also compile directly to your project, just include the .cpp and .hpp file. 

Please follow the links on the following for detailed information on how to use CCEXP library.
# CCEXP - Initialize / Usage / Shutdown
The client (user of CCEXP Library) can have as many CCEXP objects he needs. Each CCEXP object is consist of Tables of data, of different types (_i.e. int, float etc_). Each CCEXP object is also referring to a FILE, where it can write it's Tables' data when the client request it.

## Initialize
Initialization can be done with two ways; via the Constructor of CCEXP, or the Initialize() function.  
I.e. we want to initialize a CCEXP object named "DBG". Below are shown the two methods of initialization:
* Via the Constructor. 
```cpp
CCEXP::CCEXP DBG("DBG_File.ccexp");
```
* Via the CCEXP::Initialize() function
```cpp
CCEXP::CCEXP DBG;
CCEXP::Initialize(DBG,"DBG_File.ccexp");
```
## Add Tables
Each CCEXP object can have multiple tables of different data types. Adding a Table in any object can be done after object's Initialization via the function AddTable. I.e. if we want to add two tables in the "DBG" object, one for _uint32_t_ timestamps and on for _float_ positions, we can use the following lines of code.
```cpp
CCEXP::AddTable<uint32_t>(DBG, "Timestamp", "uint32");
CCEXP::AddTable<float>(DBG, "Position", "single");
// template<class T> inline void AddTable (
// 	CCEXP &obj,
// 	const char* matname,
// 	const char* typeName,
// 	size_t MaxRows = 0
// );
```
1. Each Table has an arbitrary number of columns and rows. I.e. can have 10 cols in row 0 and 5 cols in row 1.
2. During the addition of a Table, the 4rth argument can be used to limit the number of rows that will be kept.
3. A table can be easily disabled, thus not to record any data, by replacing the function _AddTable_ with the function _AddTableI_. At the previous example suppose that we don't want to record anymore the Timestamps data. Instead of changing all the references where we add data to the Timestamps Table, we replace the name at AddTable method:
```cpp
	// Table "Timestamp" will be completely ignored, easily, without lots of modifications on code!
	CCEXP::AddTableI<uint32_t>(DBG, "Timestamp", "uint32");
	CCEXP::AddTable<float>(DBG, "Position", "single");
```

## Store Data and Shutdown
Use the _StoreData()_ method to store memory data to the FILE that used during initialization.  
If the _StoreData()_ method is not called then no file will be created and all Table data will be lost at the end of the session.
Use _Reset()_ to reset the CCEXP object, clean it's Tables and all it's data. The Re-Initialize it to use it again as a new one!

```cpp
	// When we want to save all Table's data to the selected FILE.
	CCEXP::StoreData(DBG);
	// A good strategy is usually to reset the CCEXP object after StoraData().
	CCEXP::Reset(DBG);
```

### Storing a large number of data into multiple files
In case where data are too many to hold in a file, a series of files can be used, using the method _StoreIData()_.
```cpp
	CCEXP::CCEXP DBG("DBG_File.ccexp");
	CCEXP::AddTable<uint32_t>(DBG, "Timestamp", "uint32");
	
	// ..... Add Data to Tables of a CCEXP Object .....
	
	CCEXP::StoreIData(DBG);
	// This will create the file DBG_File.ccexp.0000 with all data.
	// Then all Tables' data will be cleared.
	
	// ..... Add MORE Data to Tables of a CCEXP Object .....
	CCEXP::StoreIData(DBG);
	// This will create the file DBG_File.ccexp.0001 with all later data.
	// Then all Tables' data will be cleared.

	CCEXP::Reset(DBG); // Clear also the Tables from the CCEXP object.
```


# CCEXP - Add and Delete data methods
## Adding Data
Adding data to Tables of CCEXP objects is done via different methods. Each method is consist of two overloaded methods. The first method is using the name of the Table, i.e. "Timestamp". The second method is using the Index of the Table, according to the order that the addition of the table was done in the CCEXP object. I.e. 0 for Timestamp table, and 1 for Position Table. Using indexes is a bit faster than using name, as string comparisons are avoided. Using table names however, makes the code more readable.

**List of Methods:**  

| Methods | Description |
| ------- | ----------- |
|[AddVal](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#addval) | Add 1 element at the current Column/Row position at a Table.  |
|[SetVal](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#setval) | Add 1 element at the selected Column/Row position at a Table, if it already this position exist.  |
|[AddRow](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#addrow) | Add 1 row of arbitrary number of elements at a new Row for a Table.  |
|[ReplaceRow](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#replacerow) | Replaces 1 row of arbitrary number of elements with a new Row for a Table.  |
|[AppendRow](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#appendrow) | Append 1 row of arbitrary number of elements after the last column of a given row. | 
|[InitRowByScalar](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#initrowbyscalar) | Initialize a row of a Table, with N elements with a specific number.  |
|[NewRow](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#newrow) | Denotes that the next data that will be added with AddVal will be placed in a new row.  |
|[NoNewRow](https://github.com/terablade2001/CCEXP/wiki/CCEXP-Adding-Data-Methods#nonewrow) | Cancels the NewRow effect if it is used without '1' as third argument.  |


# CCEXP - Read information and data methods
// TODO

# CCEXP - Error tracking.
// TODO