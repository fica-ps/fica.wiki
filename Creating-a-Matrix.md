## Creating a matrix

The first step for using FICA is to create a Matrix, two functions can be used for that.

```C 
    Matrix new_Matrix_c(const double* values, size_t rows, size_t cols);
    Matrix new_Matrix_r(const double *values, size_t rows, size_t cols);
```

* values - a pointer to a buffer or array of doubles, these will be the values in the matrix
* rows - the number of rows of the Matrix.
* cols - the number of columns of the Matrix.

the difference between ``new_Matrix_c`` and ``new_Matrix_r`` is that _c means column first, so it will build the matrix column by column, and _r is row first, so it will the Matrix build row by row.

For example:

```
// for the array 
double values[4] ={1.0, 2.0, 3.0, 4.0};

new_Matrix_c(values,2,2);
// this creates the matrix:
// 1.0 3.0
// 2.0 4.0

Matrix m2 = new_Matrix_r(values,2,2);
// this creates the matrix:
// 1.0 2.0
// 3.0 4.0
```

Finally each Matrix created must be free'd using 

```C
free_matrix(Matrix m)
```