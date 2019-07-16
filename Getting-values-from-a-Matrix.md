To get values from a Matrix, the user must call the function: 

```C
double *copy_Matrix(Matrix matrix, double* buffer, bool dealloc);
``` 
This function copies the values in ``matrix`` to a buffer, the buffer can be provided by the user.
However if the buffer is ``NULL``, the function will dynamicly allocate a new pointer to a buffer.

The user can choose to free the Matrix's resources by calling the function with value ``true`` in the ``dealloc``
parameter.

If the user needs to know the size of a Matrix to previously allocate a buffer, it can use 

```C
unsigned int size(Matrix matrix)
```
to get the number of elements of the ``matrix``.