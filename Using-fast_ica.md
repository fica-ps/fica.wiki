th fast_ica function has the following signature:

```C
Matrix fast_ica(Matrix dataset, Matrix ini_weights, Matrix white_mat, ICA_Params parameters);
```
The simplest way to use is with default parameters

```C
Matrix dataset =//... initialize the matrix;
fast_ica(dataset, NULL, NULL, default_ica_parameters());
```
In this case the ``fast_ica`` will use logcosh as a contrast function with no scaling, generate weights randomly, with a convergence tolerance of 0.0001 and PCA as a whitening method.

``fast_ica`` is highly parametrizable, the user can provide it's own whitening matrix, it's own initial weights and using the ``ICA_params`` structure, it's own seed for random generation.

However there are priorities when using ambiguous parameters:

1. ``ini_weights`` and ``white_mat`` are always used if not ``NULL``.

2. If ini_weights is ``NULL`` the seed will be randomly generated from the value pointed by ``ICA_Params.seed``.

3. If ``ICA_Params.seed`` is ``NULL``, ``fast_ica`` will use the ``time()`` to generate a random seed.

4. If ``white_mat`` is ``NULL``, fastica will use ``ICA_Params.white_type_id`` as whitening method.