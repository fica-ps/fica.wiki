to call fast_ica an ICA_Params struct must be provided:

```C
    typedef struct {
        unsigned int n_components;
        double conv_threshold;
        double alpha;
        WhiteningTypeId white_type_id;
        ContrastFunctionId cont_func_id;
        bool verbose;
        unsigned int *seed;
    } ICA_Params;
```

* n_components - the number of components to be separated.

* conv_threshold - the minimum accepatable value for convergence.

* alpha - the scaling parameter for the contrast function.

* white_type_id - an enumeration to select the whitening technique PCA  

```C
       typedef enum {
          PCA   = false,
          ZCA   = true
       } WhiteningTypeId;
```
PCA for false for Principal Component Analysis whitening, ZCA or true for Zero-phase Component Analysis whitening.

* cont_func_id - the selector for the contrast function: 

```C
    typedef enum {
        LOGCOSH = 0,
        EXPONENTIAL = 1
    } ContrastFunctionId;
```

* LOGCOSH or 0 to use a logcosh function derivatives, EXPONENTIAL or 1 to use exponential funcion derivatives.

It's also possible to use default parameters with the number of componenents depending on a certain dataset matrix:

```C
ICA_Params default_ica_params(Matrix dataset); 
```

This will return the following structure:

```C
ICA_Params {
            cols(m), // number of components equal to the number of columns
            0.0001,
            1.0,
            100,
            PCA,
            LOGCOSH,
            false,
            NULL
}
```