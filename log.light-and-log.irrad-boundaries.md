One of the questions that is not explained much is how should one select the boundaries for the light level and the irradiance.
There is no straightforward way to do it so I recommend following values for the tags I've tried:

tag type | minimum value | maximum value | log light borders | log.irrad.borders 
----------|---------------|---------------|-------------------|------------------
BAS tag  | 0             | 64            | log(c(2,63))      | c(-5.75, 1.5)     
Intigeo tag |  |  | c(2.5, 8) | c(-3, 1.5)