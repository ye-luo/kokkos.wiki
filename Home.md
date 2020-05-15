Welcome to the kokkos wiki!

#Recipes
### serial gcc
```
cmake -DKokkos_ENABLE_TESTS=ON ..
```

### CUDA nvcc
```
cmake -DKokkos_ENABLE_TESTS=ON -DKokkos_ENABLE_CUDA=ON -DCMAKE_CXX_COMPILER=/home/yeluo/opt/kokkos/bin/nvcc_wrapper -DKokkos_ARCH_PASCAL61=ON -DLIBDL_LIBRARY=/usr/lib/x86_64-linux-gnu/libdl.so ..
```

### HIP hpcc
```
cmake -DKokkos_ENABLE_TESTS=ON -DKokkos_ENABLE_HIP=ON -DCMAKE_CXX_COMPILER=hipcc -DLIBDL_LIBRARY=/usr/lib/x86_64-linux-gnu/libdl.so ..
```

### OpenMPTarget clang
```
cmake -DKokkos_ENABLE_TESTS=ON -DKokkos_ENABLE_OPENMPTARGET=ON -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_FLAGS="-fopenmp-targets=nvptx64" -DLIBDL_LIBRARY=/usr/lib/x86_64-linux-gnu/libdl.so ..
```

### OpenMPTarget aomp
```
cmake -DKokkos_ENABLE_TESTS=ON -DKokkos_ENABLE_OPENMPTARGET=ON -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_FLAGS="-fopenmp -fopenmp-targets=amdgcn-amd-amdhsa -Xopenmp-target=amdgcn-amd-amdhsa -march=gfx906" -DLIBDL_LIBRARY=/usr/lib/x86_64-linux-gnu/libdl.so ..
```