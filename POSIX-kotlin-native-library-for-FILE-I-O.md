# file library for kotlin native POSIX
hi everybody
if you using kotlin native you can't embed java in your kotlin code
but you can using from C and C++ code.

when you want to read and write in the file, you shod call with c language.
c language is fast and portable programming language but her speed of development of C, is bad and you shod implementation any things!

we provide the `file` library for you.

# Installing

cloning library from my github reposetory

$ `https://github.com/alirezaarzehgar/kotlin_file.git`

change directory to kotlin_file

$  `cd kotlin_file`

make and install library

$  `make`

mazel tov! you installed `file` library and tou can import it

# Documentation 

if you want to using file library in kotlin-native you shod `import file` library in your project
* first step
 
`import file.*`

when you can using from all her classes

# read all file contents
```
import file.*

fun main()
{
     var f = file("fileName.txt")

     var text: String = f.input().readAll()

     println(text)
}
```

compile main.kt : 

$  `kotlinc-native main.kt -l file -o out`
$  `./out.kexe`

# write on file

```
import file.*

fun main()
{
      var f = file("fileName.txt")

      // clear file contents
      f.output().clear()

      f.output().writeToEnd("hello!")
}
```
$  `kotlinc-native main.kt -l file -o out`
$  `./out.kexe`

# methods list

* <a href="#wcClass"> wc() class </a> you can getting number of chars and lines of you file <br />

* <a href="#outPutClass">output() class </a>  -  write and remove and replace contents from file <br />
  > <a href="#clear"> clear() </a>   -  clear all file contents <br />
  > <a href="#replaceAll"> replaceAll()</a>  -  replace two string <br />
  > <a href="#writeToEnd"> writeToEnd() </a>  -  add string to end of file <br />
  > <a href="#writeToFirst"> writeToFirst() </a>  -  add string to first of file <br />
  > <a href="#removeLine"> removeLine() </a>  -  remove a line of file <br />
  > <a href="#removeRangeLine"> removeRangeLine() </a>  -  remove range of lines of file <br />

<br />

* <a href="#inputClass"> input() class </a> - read file with good options <br />
  > <a href="#readAll">  readAll() </a> - read all contents <br />
  > <a href="#readLine"> readLine() </a> - read line of file <br />
  > <a href="#readRangeLine"> readRangeLine() </a> - read any line with defined range <br />
  > <a href="#readRow"> readRow() </a> - read a row <br />
  > <a href="#search"> search() </a> - searching in file <br />
  > <a href="#head"> head() </a> - implementation head <br />
  > <a href="#tail"> tail() </a> - implementation tail <br />
  > <a href="#readColumn"> readColumn() </a> - read one contents column <br />


# code examples

<h2 id="wcClass"> wc() inner class </h2>

### code example :

```
import file.*

fun main()
{
    var numberOfChar: Int = file("FileName.txt").wc().char()
    var numberOfLine: Int = file("FileName.txt").wc().line()

    println("wc FileName : \nchar : $numberOfChar \nline : $numberOfLine")
}

```

## <h2 id="outPutClass"> output() inner class </h2>

create new objject from file class

### code example :

```
import file.*

fun main()
{
	var f = file("fileName.txt").output()
}
```

<h2 id="clear"> clear() </h2>

if you want to clear file contents you can `clear()`

### code example :

```
import file.*

fun main()
{
	file("fileName.txt").output().clear()
}
```

<h2 id="replaceAll"> replaceAll() </h2>

if want to change the word or paragraph in all of file contents you shod using `replaceAll()` method

#### prototype :
`open fun replaceAll(oldChar: String, newChar: String)`

### code example :

```
import file.*

fun main()
{
	file("fileName.txt").output().replaceAll
}
```

<h2 id="writeToEnd"> writeToEnd() </h2>

if you want write the word, number, paragraph into end of file

#### prototype : 
`open fun writeToEnd(str: String)`

### code example :

```
import file.*

fun main()
{
	file("fileName").output().writeToEnd("hello ali")
}
```

<h2 id="writeToFirst"> writeToFirst() </h2>

if you want write the word, number, paragraph into first of file

#### prototype : 
`open fun writeToFirst(str: String)`

### code example :

```
import file.*

fun main()
{
	file("fileName").output().writeToEnd("hello ali")
}
```

<h2 id="removeLine"> removeLine() </h2>

when you need to remove a line of one file, you can use `removeLine()` method

#### prototype : 
`open fun removeLine(num: Int)`

you shod just enter a number

### code example : 
```
import file.*

fun main()
{
	file("fileName.txt").output().removeLine(5)
}
```

<h2 id="removeRangeLine"> removeLine() </h2>

when you need to remove anyy line of one file, you can use `removeRangeLine()` method

#### prototype : 
`open fun removeLine(num: Int)`

you shod just enter two number, number of first and end of range

### code example : 
```
import file.*

fun main()
{
	file("fileName.txt").output().removeRangeLine(5, 20)
}
```

## <h2 id="inputClass"> input() inner class </h2>

input class provide any methods for read value from files

## code example : 

```
import file.*

fun main()
{
	var Obj = file("fileName").input()
}
```

<h2 id="readAll"> readAll() </h2>

if you want to getting all file contents,  you shod using `readAll()` method and register to one variable

#### prototype : 
``open fun readAll(): String

## code example : 

```
import file.*

fun main()
{
	var str: String = file("file").output().readAll()
	println(str)
}
```

<h2 id="readLine"> readLine() </h2>

if you have number of line and want save her to one variable, you need to `readLine()` method 

#### prototype : 
`open fun readLine(row: Int = 1): String`

enter the number and register or use

## code example : 

```
import file.*

fun main()
{
	var str: String = file("file").output().readLine(5)
	println(str)
}
```

<h2 id="readRangeLine"> readRangeLine() </h2>

when you need to register any line of file you shod using `readRangeLine()` method, you shod passing two argument
first and end of range for getting her in string

#### prototype : 
`open fun readRangeLine(begin: Int = 1, end: Int): String`


## code example : 

```
import file.*

fun main()
{
        var str: String = file("file").output().readRangeLine(5, 10)
        println(str)
}
```

<h2 id="readRow"> readRow() </h2>

when you have excel file of a file that has order and separate with any separator you can call with `readRow()`

#### prototype : 
`open fun readRow(Sep: String = "\t", row: Int = 1): List<String>`

you shod setting separator and number of row

## code example : 

```
import file.*

fun main()
{
        var list = file("file").output().readRow(";", 10)
        for (i in list) println(i)
}
```

<h2 id="search"> search() </h2>

occasionally we need to check exist of one word or paraghraph in file then you shod call with `search()` and getting your response

#### prototype : 
`open fun search(str: String): Boolean`

put the paragraph and getting `Boolean` response

## code example : 

```
import file.*

fun main()
{
	if (file("students.txt").input().search("alirezaarzehgar")) println ("alirezaarzehgar is already")
}
```

<h2 id="head"> head() </h2>

we implementation `head` command in method mode 
if you want to getting any line from first of file you can call with `tail()` 

#### prototype : 
`open fun head(num: Int = 10): String`

put the number and getting String

## code example : 

```
import file.*

fun main()
{
	var logs: String = file("/proc/cpuinfo").input().head(10)
	println(logs)
}
```

<h2 id="tail"> tail() </h2>

we implementation `tail` command in method mode  
if you want to getting any line from end of file you can call with `tail()`  

#### prototype : 
`open fun tail(num: Int = 10): String`

put the number and getting String

## code example : 

```
import file.*

fun main()
{
         var logs: String = file("/proc/cpuinfo").input().head(10)
         println(logs)
}
```

<h2 id="readColumn"> readColumn() </h2>

if you want to extracting the column of your excel file or a file that has order you shod call with `readColumn()`

#### prototype : 
`open fun readColumn(Sep: String = " ", column: Int = 1): List<String>`

put a number and getting list of all part of column

## code example : 

```
import file.*

fun main()
{
	println(file("students_info.txt").input().readColumn(2))
}
```

## prepared by alireza arzehgar <br />
<br /> <br /> <br /> <br />
