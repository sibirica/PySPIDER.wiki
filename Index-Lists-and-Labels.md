When defining and representing library terms it is often useful to employ index notation. In index notation, a vectorial observable may be represented by a letter followed by a free index rather than by bolding the text or drawing an arrow over it. A velocity observable, for example, may be represented as:

![f1]

This is also of great use when representing a myriad of mathematical operations through [Einstein Summation Convention](https://en.wikipedia.org/wiki/Einstein_notation). The following equation, for example, states that the velocity field has no divergence:

![f2]

The `LibraryTensor` class already stores the observables and derivative orders of a `LibraryTerm`; however, it does not store its indexes. For this reason, `LibraryTerm` stores indexes in two different manners, through the `index_list` and `labels` attributes.

Notice that, for each observable, `LibraryTerm` has to store two lists of indexes, one for the observable itself and one for its derivatives. Therefore, if a `LibraryTerm` object stores `n` observables it must have `2n` lists of indexes.

In our convention, a `LibraryTerm` with `n` observables will store its indexes in a list of `2n` lists of integers, each integer represents one indexed, as defined by the following dictionary:

```
num_to_let_dict = {0: 'i', 1: 'j', 2: 'k', 3: 'l', 4: 'm', 5: 'n', 6: 'p'}
```

Then, we establish that the observable stored in the `n`th position of the `obs_list` attribute will have its indexes stored in the `(2n+1)`th positioned list of the `index_list` attribute, whereas its derivative's indexes will be stored in the `2n`th positioned list of the `index_list` attribute. For example, the Library Term representing ![f3] would have the following `index_list`:

```
[[0],[0,1],[2],[2]]
```

Moreover, it is often useful to have a manner to, given an index, obtain where it is applied. For this reason, indexes are also stored in a dictionary through the `labels` attribute. In this dictionary, the dictionary keys are the index numbers and the values are a list of where this index is applied. For example, suppose we have the observables `u` and `v` stored, in this order, alongside with the following `labels` dictionary:

```
{0: [0, 1], 1: [1], 2: [2, 3]}
```

This tells us that the index `0` (which represents `i`) is present in the `0`th and `1`st elements of our term (per our convention these are, in reverse order `u` and its differential operator). The index `1` (`j`) is present only on the `1`st element (`u` per our convention). Finally, the index `2` (`k`) is present in the `2`nd and `3`rd elements (in reverse order `v` and its derivative, per our convention). Hence, these `labels` read the same term as our `index_list`, that is, ![f3].

These two representations may be intercalated through the `index_list_to_labels` and `labels_to_index_list` functions.

NOTE: the `index_list_to_labels` function doesn't always sort the dictionary by key value.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=v_i
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=d_iv_i=0
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=d_{i}u_{ij}d_kv_k