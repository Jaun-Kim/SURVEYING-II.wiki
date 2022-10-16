# Basic data types and data structures in R

Before we start delving deep into R for geospatial analysis, we need to have a good understanding of how R handles and stores different types of data. We also need to know how to undertake different operations on data.

There are 3 main data types in R, and they are as follows:

* Numerics
* Logical (or Boolean)
* Character 

**Numercis** are any numbers with decimal values; thus 21.0 and 21.1 are both numerics. We can use addition, subtraction, multiplication, division, and so on, with these numerics. Interestingly, R also considers integer numbers to be numerics.

**Logical** data consists of TRUE and FALSE; they are mainly used for different comparisons. 

**Charcater** variable consists of text, such as the name of something. We write character values in R by putting our character values inside " ", or double quotes.


#  Variable
Just before digging any deeper, we need to know how to assign values to any variable. So, what is variable? It's like a container, which holds different values of different types (or the same type). When assigning multiple values to any variable, we write the variable name to the left, followed by an **<-** or **=** and then value. So, if we want to assign 2 to a variable x, we can write either of the two:

> `X <- 2`

or

> `X = 2`


# Data structures in R

The data structures in R are as follow:

* Vectors
* Matrices
* Arrays 
* Data frames
* Lists
* Factors


> **Vectors**

Vectors are used to store single or multiple values of similar data types in a variable and are considered to be 1-dimensional arrays. That means that the X variable we just defined is a vector. If we want to create a vector with multiple numeric values, we assign as before with one additional rules: we put all the values inside `c( )` and separate all values with, except the last value. Let's look at an example:

> `val <- c(1,2,3,4,5,6)`

> `val`

**>> [1] 1 2 3 4 5 6**

What happens if we mix different types such as both numerics and characters? It works! (A variable's name is arbitrarily names as val, but you can name your variable anything that you feel appropriate, anything!) Except in some case, such as variable names, shouldn't start with any special character:

> `X <- c(1,2.0,3.0,4,5,"Hello","OK")`

**>> [1] "1" "2.0" "3.0" "4" "5" "Hello" "OK"**


# Basic operations with Vector

Suppose the prices of 3 commodities, namely potatoes, rice, and oil were $10, $20, and $30 respectively in January 2018, denoted by the vector `jan_price`, and the prices of all these 3 elements increased by $1, $2, and $3 respectively in March 2018, denoted by the vector increase. Then, we can add 2 vectors `mar_price` and increase to get the new price as follow:

> `jan_price <- c(10,20,30)`

> `increase <- c(1,2,3)`

> `mar_price <- jan_price + increase`

> `mar_price`

**>> [1] 11 22 33**

Similarly, we can subtract and multiply. Remember that R uses element-wise computation, meaning that if we multiply 2 vectors which are of the same size, the first element of the first vector will be multiplied by the first element of the second vector, and the second element of the second vector will be multiplied by the second element of the second vector, and as such:

> `x <- c(10,20,30)`

> `y <- c(1,2,3)`

> `x*y`

**>> [1] 10 40 90**

If we multiply a vector with multiple values by a single value, that latter vlaue multiplies every single element of the vector separately. This is demonstarated in the following example:

> `x*2`

**>> [1] 20 40 60**

As a vector does element-wise computation, if we check for any condition, the condition will be checked for each element. Thus, if we want to know which values in x are greater than 15:

> `x>15`

**>> [1] FALSE TRUE TRUE**

Indexing in R or the first element of any data types stars with 1; thus, the third or fourth element in R can be accessed with index 3 or 4. We need to access any particular index of a variable with a variable name followed by the index inside `[ ]`. Thus, the third element of `x` can be accessed as follows:

> `x[3]`

**>> [1] 30**

If we want to select all items but the third one, we need to use `-` in the following way:

> `x[-3]`

**>> [1] 10 20**


# Matrix

Suppose, we also have the prices of these 3 items for the month of June as follows:

> `June_price <- c(20,25,33)`

Now if we want to stack all these 3 months in a single variable, we can't use vectors anymore; we need a new data structure. One of the data structures to rescue in this case is the matrix. A matrix is basically a 2-dimensional array of data elements with a number of rows and columns fixed. Like a vector, a matrix can also contain just one type of element; a mix of 2 types is not allowed. To combine these 3 vectors with every row corresponding to a particular month's prices of different items and every column corresponding to prices of different items in a particular month, what we can do is first combine these 3 vectors inside a `matrix()` command, followed by a `,now=3` , indicating the fact that there are 3 different items(for example, items are arraged row-wise and months are arranged column-wise).

> `all_prices <- matrix(c(jan_price,mar_price,june_price),nrow=3`

> `all_prices`

<img width="671" alt="Screen Shot 2565-10-15 at 17 51 19" src="https://user-images.githubusercontent.com/112912532/195978025-6a2eac7f-f88b-43b3-85ed-39141256adec.png">

Now suppose we change our mind and want to arrange this with the items displayed column-wise and the prices displayed row-wise; that is, the first row corresponds to the prices of different items in a particular month and the first column corresponds to the first month's(January's) prices of different items, with that arrangement continuing for every other row and column. We can do so very easily by mentioning `byrow=TRUE` inside the matrix. `byrow=TURE` arranges the values of vectors row-wise. It arranges the matrix by aligning all the elements row-wise allowing for its dimensions:

> `all_prices2 <- matrix(c(jan_price,mar_price_june_price),nrow=3,byrow=TRUE`

> `all_prices2`

<img width="786" alt="Screen Shot 2565-10-15 at 17 58 25" src="https://user-images.githubusercontent.com/112912532/195978280-1266718b-3c6b-49eb-b561-6d904b8290fa.png">

We can see that here `jan_price` is considered as the first row, `mar_price` as the second row, and `june_price`, as the third row in `all_prices2`.

# Array

Arrays are also like matrices, but they allow allow us to have more than 2 dimensions. The `all_prices2` row has prices of different items for January, March, and June 2018. Now, suppose we also want to record prices for 2017. We can do so by using `array()` and in this case we want to add two 3x3 matrices where the first one corresponds to 2018 and the latter matrix corresponds to 2017. In `array(m,n,p)`, `m` and `n` stand for the dimensions of the matrix and `p` stands for how many matrices we want to store.

In the following example, we define 6 vectors for 3 different months for 2 different years. Now we create an array by combining 6 different vectors using `c()` and by using the inside `array()` as inputs as follows:

`# Create six vectors `

> `jan_2018 <- c(10,11,20)`

> `mar_2018 <- c(20,22,25)`

> `jun_2018 <- c(30,33,33)`

> `jan_2017 <- c(10,10,17)`

> `mar_2017 <- c(18,23,21)`

> `jun_2017 <- c(25,31,35)`

`# Now Combined these vectors into array`

> `combined <- array(c(jan_2018,mar_2018,june_2018,jan_2017,mar_2017,june_2017),dim=c(3,3,2))`

> `combined`

<img width="889" alt="Screen Shot 2565-10-15 at 18 16 50" src="https://user-images.githubusercontent.com/112912532/195978908-d88cc548-874a-4e08-b172-b0820b22a354.png">

We can now see that we have 2 matrices of 3x3 dimensions, as in the output as follows:

# Data Frames

Data frames are like matrices, except for the one additional advantage that we can now have a mix of different element types in a data frame. For example, we can now store both numeric and character elements in this data structure. Now, we can also put the names of different food items along with their prices in different months to be stored in a data frame. First, define a variable with the names of different food items:

> `items <- c("potato","rice","oil")`

We can define a data frame using `data.frame` as follows:

> `all_prices3 <- data.frame(items, jan_price,mar_price,jun_price)`

> `all_prices3`

<img width="677" alt="Screen Shot 2565-10-15 at 18 30 43" src="https://user-images.githubusercontent.com/112912532/195979400-6abb9eef-f88e-47ff-bd98-f66f63898d4b.png">

Accessing elements in a data frame can be done by using either `[[]]` or `$`. To select all the values of mar_price or the second column, we can do either of the 2 methods provided as follows:

> `all_prices3$mar_price`

**>> [1] 11 22 33**

Similarly, there is the following:

> `all_prices3[["mar_price]]`

**>> [1] 11 22 33**

We now find the same output as we found by using the `$` sign

We can also use `[]` to access a data frame. In this case, we can utilize both the row and column dimensions to access elements using the row index indicated by the number before, and the column index indicated by the number after. For example, if we wanted to access the second row and third column of `all_prices3`, we would writhe this:

> `all_price3[2,3]`

**>> [1] 22**

Here, for simplicity, we will drop items column from `all_prices3` using `-` and rename the new variable as all_prices4 and we can define this value in a new vector pen as follows:

> `all_prices4 <- all_prices3[-1]`

> `all_prices4`

<img width="677" alt="Screen Shot 2565-10-15 at 18 42 33" src="https://user-images.githubusercontent.com/112912532/195979864-1098cb24-a5c2-40dc-ac6b-37f215991732.png">

We can now ee that the items column is dropped from `all_prices4` data frame.

We can add a row using `rbind()`. Now we define a new numerical vector that contains the price of the pen vector for January, March, and June, and we can add this row using `rbind()` : 

> `pen <- c(3,4,3.5)`

> `all_prices4 <- rbind(all_prices4,pen)`

> `all_prices4`

<img width="677" alt="Screen Shot 2565-10-15 at 18 46 38" src="https://user-images.githubusercontent.com/112912532/195979984-6e98e2bc-d596-406b-849f-0654b2cd13cc.png">

Now we see from the following output that a new observation is added as a new row.

We can add a column using `cbind()`. Now,suppose we also have information on the prices of potato, rice, oil, and pen for August as given in the vector `aug_price` : 

> `aug_price <- c(22,24,31,5)`

We can now use `cbind()` to add aug_price as a new column to `all_prices4` : 

> `all_prices4 <- cbind(all_prices4,aug_price)`

> `all_prices4`

<img width="479" alt="Screen Shot 2565-10-15 at 18 50 24" src="https://user-images.githubusercontent.com/112912532/195980120-6f4a09ed-e229-4699-82c7-7ec924314dfa.png">

Now all_prices4 has a new column aug_price added to it.

We can add a column using `cbind()`. Now suppose we also have information on the prices of potato, rice, oil, and pen for August as given in the vector `aug_price` :

> `aug_price <- c(22,24,31,5)`

We can now use `cbind()` to add `aug_price` as a new column to `all_prices`4 :

> `all_prices4 = cbind(all_prices4,aug_price)`

> `all_prices4`

<img width="491" alt="Screen Shot 2565-10-15 at 18 59 07" src="https://user-images.githubusercontent.com/112912532/195980426-7dab589f-7973-4a68-ac1f-ae1a9b3c51b1.png">

Now `all_prices4` has a new column `aug_price` added to it.

# Lists

Now, `items`, `jan_price` and `mar_price` have 4 elements whereas `jun_price` has 3 elements. So, we can't use a data frame in this case to store all of these values in a single variable. Instead, we can use Lists. Using `list`s, we can get almost almost all the advantages of a data frame in addition to its capacity for storing different sets of elements (columns in the case of data frames) with different lengths :

> `all_prices_list2 <- list(items,jan_price,mar_price,jun_price)`

> `all_prices_list2`

<img width="601" alt="Screen Shot 2565-10-15 at 21 15 40" src="https://user-images.githubusercontent.com/112912532/195985886-d88252b9-6b87-41ac-8558-ee046a134589.png">

We can now see that `all_prices_list2` has a different structure than that of a data frame.

Accessing list elements can be done by either using `[]` or `[[]]` where the former gives back a list and the latter gives back elements in its original data type. We can get the values of `jan_price` in the following way:

> `all_prices_list2[2]`

<img width="453" alt="Screen Shot 2565-10-15 at 21 19 17" src="https://user-images.githubusercontent.com/112912532/195986002-5d45e7ce-f128-459d-a1d3-010ac3c8b1ae.png">

Using `[]`, we are returned with the second element of `all_prices_list2` as a list again.

Note that, by using [], what we get back is another list and we can't use different mathematical operations on it directly.

> `class(all_prices_list2[2])`

**>> [1] "list"**

We can get this data in original data type (that is, a numeric vector) by using `[[]]` instead of `[]` :

> `all_prices_list2[[2]]`

**>> [1] 10 20 30 15**

We can see that it is numeric and we can check further to confirm that it is numeric:

> `class(all_prices_list2[[2]])`

The following result confirms that it is indeed a numeric vector:

**>> [1] "numeric"**

We can also create categorical variables with factor().

Suppose we have a numeric vector `x` and we want to convert it to a `factor`, we can do so by following the code as shown as follows:

> `x <- c(1,2,3)`

> `x <- factor(x)`

> `class(x)`

**>> [1] "factor"**

# Looping, functions, and apply family in R

Looping allows us to do repetitive task in a couple of lines of code, saving us much effort and time. Functions allow us to write a block of instructions that could be modified to work according to the way they are being called. Combining the power of looping, functions, and apply family in R allows us to loop thru the elements of a data type, or similar, and apply a function or use a block of instructions on each of these.

# Looping in R

Suppose we want to loop thru all the values of the jan_price column inside all_prices4 and square them and return them. We can do so in the following way:

> `jan <- all_princes4$jan_price`

> `for(price in jan){`

> `print(price^2)`

> `}`

<img width="353" alt="Screen Shot 2565-10-16 at 11 13 56" src="https://user-images.githubusercontent.com/112912532/196014677-1ef41ef7-29ea-4974-8735-a5dbc9f992cf.png">

This prints a square of all the prices in January as follows.

# Functions in R

We can also achieve the previous result by using a function. Let's name this function square:

> `square <- function(data){`

> `for(price in date){`

> `print(price^2)`

> `}`

> `}`

> `square(all_prices4$jan_price)`

<img width="371" alt="Screen Shot 2565-10-16 at 11 19 14" src="https://user-images.githubusercontent.com/112912532/196014819-fba74db2-27b7-4c8b-9c75-fcd39de853ab.png">

The following output also shows the squared price of jan_price.

Now suppose we want to have the ability to take elements to any power, not just square. We can attain it by making a little tweak to the function:

> `power_function <- function(data,power){`

> `for(price in data){`

> `}`

> `}`

> `power_function(all_prices4$jun_price,4)`

<img width="437" alt="Screen Shot 2565-10-16 at 11 24 15" src="https://user-images.githubusercontent.com/112912532/196014928-c148474f-f59b-4e39-9ee7-c0ac510c5cac.png">

We can see that the jun_price column is taken to the fourth power as follows.






