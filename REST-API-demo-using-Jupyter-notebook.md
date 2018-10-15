### Install Jupyter notebook

```
$ sudo pip install jupyter
```
```
$ pip list | grep jupyter
jupyter                            1.0.0      
jupyter-client                     5.2.3      
jupyter-console                    5.2.0      
jupyter-core                       4.4.0      
```
```
$ jupyter --version
4.4.0
```
### Start the notebook server 
run this command to start the notebook server from the command line
```
$ jupyter notebook
```
By default, the notebook server starts on port 8888  
It opens your default web browser to this URL. You should see the notebook open in your browser.


How do I open a specific Notebook?

The following code should open the given notebook in the currently running notebook server, starting one if necessary.

jupyter notebook notebook.ipynb

