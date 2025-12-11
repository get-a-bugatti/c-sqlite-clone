### Two ways to solve the %s bufferoverflow problem in scanf() :

1. define a macro that expands to a fixed-size stirng literal like `insert %d %32s %255s`. This means, for second value it enters 32 chars into buffer, and auto-adds `\0` at the end.

   - Two ways to do this :
     a. Directly write ` insert %d %32s %255s`
     b. Wriste it in `%" STR(COLUMN_USERNAME_SIZE) "s` combining with STR macro.

2. ## Check every value before copying into a struct row, by separating values using whitespace as delimiters through `strtok()`.
   => REMINDER : `strtok` destroys the initial buffer by adding terminators `/0` in them.

### C treats single quotes `' '` and double quotes `" "` differently.

- ' ' = character literal → produces an int
- " " = string literal → produces a char array (char)\*

### To handle compartmentalization of fields in a Row struct :

- Must know sizes of each field in the Struct.
  - define a function that calculates it using `sizeof()`, and null pointer `(Struct*)0`.
  - next use offsets and field sizes to make them mathematically next to each other.
  - calculate the entire Row size.

### Serialization & Deseralization from Row (struct) into bytes, and bytes into Row (struct).

- WHY DO Serialization & deserialization here ?
  -> we can only store it(ID, USERNAME, EMAIL) as `struct` format in the program's memory.
  -> if we want to STORE IT INTO DISK, we need to convert it into bytes, i.e., store it in actual memory locations (using pointers).

- ## HOW TO :
  - TWO FUNCTIONS : serialize and deserialize with Row* and void* types, and just exchange memory with memcpy().
  - usable for disk persistence.

### HOW DO WE STORE data (ROW's) temporarily before writing Persistence to DISK.

- the smallest unit of data here that is allocated memory should be a `row struct`.
- we will allocate memory addresses to rows.
- rows will be next to each other and together, they will form a page, and pages will be an array inside a Table.
- so we will have to make a function to define how to give rows a specific memory inside a Table.
- we make a function `row_slot` that does the above (determines where in table, row is given a memory space, and returns a memory address).
- ** rough structure of how its going to be : **
  table (struct)-> pages (arr - pages[]) -> each page -> rows -> data
  table to pages relation : 1 to N.
  pages to rows relation : 1 to N.
  -> need to define sizes of each data sructure.

  assumptions :
  -> each page will have fixed number of rows, lets say 100.
  -> each row will have a fixed size.

  -> lets define each page_size as 4096 (4kb), similar to pages in actual virtual memory .

  1. table : void\* pages[], int row_num
  2. pages :

### How do we determine the TABLE and row_num incoming data is going to be stored at ?

- Initialize table first.
- in `new_table() function, defie a Table structure, and allocate memory to it.
- Make sure each pages has something, a `NULL` value by defualt.
- return address of that Table.

- Also make another function to clean up memory allocated to that Table, once program is done running.
- for this, we make `free_table` function.

- ## for `row_num` : it is going to be 0 (initially) , and sequentially increase by 1.
- there will be a `row_offset` and `byte_offset` value in `row_slot` function, that will calculate a row's address and distance away from main page line.
