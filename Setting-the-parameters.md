To include parameters the structure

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

// where WhiteningTypeId is 
       typedef enum {
          PCA   = false,
         ZCA   = true
       } WhiteningTypeId;

// And ConstrastFunctionId is
    typedef enum {
        LOGCOSH = 0,
        EXPONENTIAL = 1
    } ContrastFunctionId;
```