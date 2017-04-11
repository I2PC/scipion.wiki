

# PyCharm IDE

### Getting started

* Download PyCharm's community version [here](https://www.jetbrains.com/pycharm/download/#section=linux). Install following the instructions for your platform. 
* Clone Scipion git repository in your machine:
  `git clone https://github.com/I2PC/scipion.git`
* Create a new Scipion project (File -> New Project. Enter your Scipion directory in Location).

## Debugging
Start PyCharm from your terminal with the following commands:
```
export LD_LIBRARY_PATH=<your-scipion-dir>/software/lib/
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
charm
```
You will need to start debugging (Run -> Debug Scipion) and select the process you're debugging (Run -> Attach to local process).