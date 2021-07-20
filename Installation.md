# Installation was a bit of a process, so here's what I did

### 1. `make` Using Makefile. 

This will build the majority of the C and C++ code. I was able to do this without issue

### 2. Setting up the Mex files

Open a Matlab console and cd to the `matlab` directory. Try running the `make.m` file in Matlab

If this fails, which it did for me you can run the following two commands:

```
>> mex dc3dm_mex.cpp ../src/RectMeshUnstruct.cpp ../src/Triangulation.cpp ../src/MeshAnalyzer.cpp ../src/CodeAnalysis.cpp MexUtil.cpp -lmwblas -lmwlapack
```

and
 
```
>> mex hmmvp.cp ../src/Hmat.cpp ../src/HmatIo.cpp -lwmblas -lwmlapack
```

It seems like either `make.m` or the two above commands will need to be ran every time you start a new Matlab session. 
