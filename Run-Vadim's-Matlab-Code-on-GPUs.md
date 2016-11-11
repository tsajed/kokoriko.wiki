# Instructions for Running Vadim's Matlab code

## If there's only 1 GPU, change code in batchEpoch.m : 
`gpuIndex = temp.ID;` -> `gpuIndex = 1;`

## Now you have to compile matconvnet in your machine
`cd matconvnet-1.0-beta20`
`cd matlab`
`vl_compilenn('enableGpu', true, 'cudaMethod', 'nvcc')`

## Now run batchEpoch.m inside vadim-secret-code folder
`batchEpoch()`
