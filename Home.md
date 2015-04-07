Usage:
  
>var loader = new Script_loader();  
>var url = "myscript.js";  
>loader.load( url );  
>  
>// do something with the dynamicly loaded javascript  
>  
>loader.unload( url );  
>  
>// load another file that may conflict with myscript.js  

Or:  

> loader.load( url, function(){  
>	
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// call function loaded in url  
> });  
