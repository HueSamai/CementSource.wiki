Cement files (files with the .cmt) store info about a mod. It doesn't contain any of the mod files itself, just info. It is worth to mention in code, the class which handles Cement files is called ModFile. 

## Syntax
Cement files are made up of parameters, separated by new lines. Each parameter is composed of three sections: the attributes, the name and the value.
The parameter name, acts as the key, to which we can access the parameter value from, and the attributes give us additional info about a parameter.

### Attributes
Attributes are a way to give additional information about a parameter. One easy example of this to understand, is the mod menu. The mod menu identifies which parameters are editable, by looking for all parameters tagged with the 'Editable' attribute. The mod menu also uses attributes to check what data type a specific parameter is. For instance, if a parameter has a 'Float', 'Integer', 'String', or 'Boolean' attribute, it will handle how the values are read from the user.

These are how attributes are declared in a parameter:
```yaml
[Editable] [Float]
```

Each attribute's name is surrounded with square brackets, and comes before the parameter name. You can have any number of attributes.

### Parameter name and value
Next we must define a parameter name for our parameter. A parameter name is a way to identify, which parameter we want to access the value of. For instance, the 'Name' parameter is used by Cement to store the name of a mod. So in code, we can just ask an instance ModFile class to tell us the value of the 'Name' parameter. A parameter name can consist out of any characters except, equal signs or spaces.

After the parameter name comes an '=' sign, to let Cement know the characters after the equal sign is the value of the parameter. The parameter value can include characters.

IMPORTANT NOTE: whitespace is removed after attributes but not before and after the '=' sign.

Here's an example of a completed Cement parameter:
```yaml
[Editable] [Boolean] UseCustomMenu=true
```

In this example, the parameter has two attributes, 'Editable' and 'Boolean', it has a name of 'UseCustomMenu', and a value of 'true'.

## An example of a Cement file, with multiple parameters
This Cement file comes from the Gore mod.

```python
Name=Gore
Author=dotpy
Message=This is a custom message!
[Editable] [Float] VelocityThreshold=14
Links=https://raw.githubusercontent.com/HueSamai/Gore/master/Gore.dll,https://raw.githubusercontent.com/HueSamai/Gore/master/gore,https://raw.githubusercontent.com/CementGB/modules/main/PoolingModule/PoolingModule.cmt
LatestVersion=https://raw.githubusercontent.com/HueSamai/Gore/master/version
```
