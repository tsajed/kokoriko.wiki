# Instructions for Running Vadim's Matlab code

## If there's only 1 GPU, change code in batchEpoch.m : 
`gpuIndex = temp.ID;` -> `gpuIndex = 1;`

## Now you have to compile matconvnet in your machine, if you have NVIDIA GPU
`cd matconvnet-1.0-beta20`

`cd matlab`

`vl_compilenn('enableGpu', true, 'cudaMethod', 'nvcc')`

## Now run batchEpoch.m inside vadim-secret-code folder
`batchEpoch()`

### If your gcc version is new and compilation of matconvnet is failing, install an older version of gcc 4.7.x and link it to your local user. If compilation is not working because matlab compiler is not installed, install it from https://www.mathworks.com/products/compiler/mcr/
