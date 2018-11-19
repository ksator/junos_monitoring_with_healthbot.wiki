# About pyang

You can use pyang to:
 - Validate YANG modules against YANG RFCs
 - Convert YANG modules into equivalent YIN module (XML).
 - Generate a tree representation of YANG models for quick visualization.

# Pyang installation

pyang installation from pypi: 
```
pip install pyang
```


# validate yang modules

Example: let's validate the modules openconfig-bgp.yang and openconfig-interfaces.yang from openconfig github repository

## Get Openconfig yang modules 
clone the openconfig repository
```
git clone https://github.com/openconfig/public.git
ls public
```
## move all the yang files from Openconfig to the same directory

The YANG modules openconfig-bgp.yang and openconfig-interfaces.yang import other YANG modules: so we need to make sure pyang can find all these yang modules 

move all the yang files to the directory yang_modules
```
mkdir yang_modules
cp public/release/models/*.yang yang_modules/.
cp -R public/release/models/*/*.yang yang_modules/.
ls yang_modules
cd yang_modules
```

## validate yang modules

```
pyang openconfig-bgp.yang
pyang openconfig-interfaces.yang 
```

# Generate a tree representation of YANG models for quick visualization

```
pyang -f tree openconfig-bgp.yang 
```
```
pyang -f tree openconfig-interfaces.yang
```
```
pyang openconfig-interfaces.yang -f tree --tree-path=/interfaces/interface/state
```
```
pyang openconfig-bgp.yang -f tree --tree-path=/bgp/neighbors/neighbor/state --tree-depth=5
```

