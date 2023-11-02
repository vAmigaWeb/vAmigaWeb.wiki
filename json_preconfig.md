for more complex preconfiguration scenarios it turned out, that the hash separated `#key=value` pair notation was a bit limited. Especially when configuring collections or nested objects.  


JSON is now another great way to express preconfiguration in vAmigaWeb. What we can do more with it is described in [[preconfig of scripts and buttons|preconfig]]

basically we can express all previous settings as in the hash separated key value pair notation. Plus we can now define action buttons with action scripts ... even autorun scripts are possible that start background scripts which in turn can provide input/output data interaction of the emulated Amiga with the internet.

example of auto starting 

https://vamigaweb.github.io/#{"AROS":true,"wide":true,"border":false,"warpto":1000,"url":"https://vamigaweb.github.io/doc/media/traprunner.adf"}

example of an `startup_script`

https://vamigaweb.github.io/#{"AROS":true,"startup_script":"alert(`'helloworld'`)"}


example of starting it with gpu rendering enabled:

https://vamigaweb.github.io/#{"gpu":true}

