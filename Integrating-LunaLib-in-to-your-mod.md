To add LunaLib as a dependency, you want to include this config line in your mod_info.json  
LunaLib requires LazyLib, so you want to include this too, if you havent already.  

```
"dependencies": 
[
	{
		"id": "lw_lazylib",
		"name": "LazyLib",
		},
		{
		"id": "lunalib",
		"name": "LunaLib",
	},
]
```

To access LunaLibs methods and classes, you need to add ```LunaLib.jar``` as a reference in your project.  
All imports start with ```lunalib.``` 