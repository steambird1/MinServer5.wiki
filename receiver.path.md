This variable is a string (as requested path), include all components (e.g. parameters like `?a=b&c=d`).
You can process this string by using this class:
```
class path_resolver:
	function resolve path:
		set this.args=new dict
		set this.path=""
		set argmode=false
		set mykey=""
		set myvalue=""
		set inkey=true
		for i=0~len path:
			if (path#i)="?":
				set argmode=true
			else:
				if argmode:
					if (path#i)="&":
						set inkey=true
						set this.args:mykey=myvalue
						set mykey=""
						set myvalue=""
					elif (path#i)="=":
						set inkey=false
					else:
						if inkey:
							set mykey=mykey+(path#i)
						else:
							set myvalue=myvalue+(path#i)
				else:
					set this.path=this.path+(path#i)
		set this.args:mykey=myvalue
```