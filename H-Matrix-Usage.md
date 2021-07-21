Once the KVF files have been created and the H-matrix compiled from them, we can read the matrix into memory and perform operations on it. 

### Reading an H-matrix into memory 

Reading a matrix into memory is fairly trivial. 

```
hm = hmmvp('init', hm_file);
```

where `hm_file` is the same name as the `hm_write_filename` in the compress KVF structure. 

### Size of matrix 

The size of the matrix can be found as follows

```
m = hmmvp('getm', hm);
n = hmmvp('getn', hm);
```

### Matrix Vector Product

Matrix Vector Products (MVP) can be calculated on across the entire matrix, or on a subset of rows and/or columns

A basic, full MVP is calculated as follows

```
Y = hmmvp('mvp', hm, X);
```

where `hm` is the matrix that was previously read into memory, and `X` is some vector of length `n`. 

If we want to take a subset of row or column space for the MVP we can do so as follows

```
rs = 1:2:m;
cs = 1:3:n;
Y = hmmvp('mvp', hm, X, rs, cs);
```

Where `m` and `n` are as defined above. Replacing either or both of `rs` or `cs` with an empty set `[]` will perform full MVP in that dimension.