The end goal here is to create three `.kvf` files: mesh, build and compress. In general, making a .kvf file is accomplished by calling the `dc3dm.WriteKvf()` function and passing into it a struct with certain parameters. 

In the `ex.m` file, parameter definitions are mostly taken care of in the `set opts()` and `make_props()` methods, while a few definitions are left to the methods that actually create the `.kvf` files; `write_mesh_kvf`, `write_build_kvf`, and `write_compress_kvf`. In practice, definition can be done in any way, as long as the following parameters are present for each key value file construction. 

### Mesh Key Value File

This is the basic file that contains information on the fault setup. Parameters are as follows:
* `mesh_write_filename` : filename
* `do_uniform` : boolean for uniform/nonuniform mesh
* `min_len` : min/max lengths are unimportant if `f` is well behaved
* `max_len` 
* `x` : horizontal dimension of fault
* `y` : vertical dimension of fault
* `f` : resolution function for each cell. In `ex.m` defined as a function of h\*. This seems to be where information about the velocity weakening region is passed in
* `command` : should be 'mesh'
* `kvf` : in `ex.m` this is the same as `mesh_write_filename` with a '_m' suffix. 

### Build Key Value File
The build file takes the following parameters:
* `mesh_read_filename` : same as `mesh_write_filename` from above 
* `build_write_filename` : 
* `depth_min` : if this is zero, then one of the boundaries will be a free surface
* `dipdeg` : if positive and `depth_min`==0, then the north boundary will be the free surface 
* `ewpbc` : I think a boolean for if the fault is 'periodic along-strike'
* `svbc` : velocity boundary condition at deep boundary (ie south if `dipdeg`>0)
* `neighborhood` : not entirely sure what this does
* `bc_periodic_nlayers` : not sure
* `command` : should be 'build'
* `kvf` : same as `build_write_filename` with a '_p' suffix

### Compress Key Value File
The compress file takes the following parameters:
* `src_disl` : vector, seems to be created as a function of plate rate in `ex.m`?
* `rcv_trraction` : also vector, similar to above 
* `component` : unsure 
* `mesh_read_filename` : file of previously created mesh
* `build_read_filename` : file of previously created build 
* `tol` : unsure
* `hm_write_filename` : output file 
* `allow_overwrite` : boolean for if any existing file should be overwritten 
* `mu` : sheer modulus
* `nu` : poisson ratio 
* `nthreads` : number of threads to use during compression 
* `command` : should be 'compress'
* `kvf` : path to file. Same as `hm_write_filename` with an added '_p' suffix. 

***

After creating the .kvf files, run the following command in a shell (not Matlab):

```../dc3dm-main/bin/dc3dm ./tmp/mesh.kvf```

replacing `mesh.kvf` with the file path to the mesh KVF file. Repeat with the other two KVFs. 

Once those three commands have been run, the hierarchal matrix has been constructed and compressed and is ready for use

*** 

## Example

In `ex.m`, problem set up is mostly handled in the `setopts()` and `make_props()` methods, the output of which is passed into different functions that create the individual KVF files. Here we take a more linear approach 

### General Set Up

```
do_uniform = 0;
neighborhood = 0;
max_len = inf;
nthreads = 4
dir = 'tmp/'
strike_len = 1000;

n = 1001
x = linspace(-0.5*strike_len, 0.5*strike_len, n);
y = linspace(-0.5*strike_len, 0.5*strike_len, n);

[X Y] = meshgrid(p.x, p.y);

p.b = 0.015*one;
p.a = 0.02*one;
% defining a circle to be velocity weakening
circle = X.^2 + Y.^2 <= radius.^2;
p.a = p.a-(circle*0.01);

one = ones(size(X));
p.sigma = 50*one;
```

### Creating the mesh KVF
```
m.mesh_write_filename = [dir 'mesh'];
m.do_uniform = do_uniform;
m.min_len = 0;
m.max_len = max_len;
m.x = x;
m.y = y;
m.f = one;
m.command = 'mesh';
m.kvf = [m.mesh_write_filename '_m'];
dc3dm.WriteKvf(m.kvf, m, true);
```

***

### HMMVP only set up

This doesn't really apply to this repo specifically, but I'm going to put it here because it's related 

You can also build h-matrices using only the hmmvp package. The process is similar but only requires one .kvf, which takes the following fields:

* `command` : should be 'compress'
* `write_hmat_filename` : filename to write to 
* `kvf` : same as above but with a '.kvf' suffix added
* `greens_fn` : seems like only option is 'inverse-r'
* `err_method` : default is 'mrem-fro'
* `tol` : error tolerance for h-matrix 
* `eta` : controls cluster setup
* `X` : geometry of the h-matrix 
* `order` : order of the singularity, he used 3 in the example 
* `delta` : unsure, he used 1e-4 in the example
* `allow_overwrite` : boolean for if its okay to overwrite files with the same name