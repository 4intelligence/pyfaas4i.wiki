# Services submodule
Functions to allow users to access 4casthub with PyFaaS through 2-factor-authentication. 

## services.login()
**function <span style="color:orange">login</span>()**

This function must be called before any interaction with the 4casthub environment.
It will provide the user with the login steps to use PyFaaS for modelling.


### **Examples**
```python
from pyfaas.faas import login
login()
```
