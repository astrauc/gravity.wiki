# How to use Gravity with rust

Using rust with gravity is a somewhat straightforward process. Right now, it is currently only available to be added from a git repository [here](https://github.com/astrauc/gravity.git).

Simply add this repository to the dependencies section in your Cargo.toml and cargo will automatically build gravity for you.

However, currently the gravity build system is not allowing for the creating of static libraries that contain all necessary references, so rust is forced to (suboptimally) link with shared libraries (e.g. .so files on linux). When building your rust project, at runtime you might face an error where you cannot find the libraries. In order to solve this you can either 

* add the libraries to your LD_LIBRARY_PATH environmental variable
* create a build script to do that for you 
  *  

the files should be located in ~/.cargo/git/checkouts/gravity-<some_hash>/<commit_hash>/build/install/lib/

you can also use 
```sh
find / -name libgravity.so
```
to find where it is stored.

Another option is follow the cmake instructions first, then add gravity cargo as a dependency for your project