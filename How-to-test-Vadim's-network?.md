```bash
cd /path/to/vadims-secret-code
matlab
```




in matlab
```matlab
cd matconvnet-1.0-beta20
#edit the compile.m file to suite your needs
compile
cd ..
load /path/to/vadims/network.mat
net = vl_simplenn_tidy(var)
feedSpectrogramIntoNetwork(net, '/path/to/private-kokoriko/images', 'path/to/private-kokoriko/overlay.xml')
```