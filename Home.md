# Dev Notes

### 1. Debug SplitFS using GDB
1. `export NVP_TREE_FILE=/home/om/wspace/SplitFS/splitfs/bin/nvp_nvp.tree`
2. Run the gdb command for your program
3. `set exec-wrapper env 'LD_PRELOAD=/home/om/wspace/SplitFS/splitfs/libnvp.so'`