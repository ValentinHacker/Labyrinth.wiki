### What's this??  
**Labyrinth** is a folder creation tool that creates a labyrinth of folders inside the specified folder and moves all items of that folder to the path given... Confused?  
Suppose we have a folder called `vids`, we pass that folder to Labyrinth, it creates *one* subfolder for *each* number of this sequence : `1,2,3,4,5,6,7,8,9` (default)  
Then it repeats the operation for each one of the folders it created until it reaches a specific depth (default is 2) and then puts the items of the root folder at the designated path, e.g. : `root/5/8`.  
  
***  
  
# How to use  
- Run as script : ``cd labyrinth && where=vids censor="123456789".split("") pass=5/8 leng=2 mode=override npm start --no-deprecation``  
- Run as module :  
```javascript
require("labyrinth")(where, censor, pass, depth, mode)
```  
  
> 'mode' can only hold the value 'override' (default) which informs Labyrinth to erase the previous labyrinth created and not to move those spam folders to target.