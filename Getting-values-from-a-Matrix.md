To get values from a Matrix, the user must call the function: 

```C
double *copy_Matrix(Matrix matrix, double *buffer, bool dealloc);
``` 
This function copies the values in ``matrix`` to a buffer, the buffer can be provided by the user.
However if the buffer is ``NULL``, the function will dynamically allocate a new pointer to a buffer.

The user can choose to free the Matrix's resources by calling the function with value ``true`` in the ``dealloc``
parameter.

If the user needs to know the size of a Matrix to previously allocate a buffer, it can use 

```C
unsigned int size(Matrix matrix)
```
to get the number of elements of the ``matrix``.

### Usage examples

Given the object ``Matrix m;``, previously created:

```C
// copy values without a buffer or releasing `Matrix m`
double* mat = copy_Matrix(m, NULL, false);
free_Matrix(m);

// copy values values with a dynamically allocated buffer and releasing `Matrix m`
double* buffer = (double*) malloc(sizeof(double) * size(m));
double* mat = copy_Matrix(m, buffer, true);
```
