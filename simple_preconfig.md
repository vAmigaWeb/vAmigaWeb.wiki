the vAmigaWeb can be preconfigured in a simple hashtag key value notation. For more complex preconfiguration you might want to use JSON notation, which enables a more complex preconfiguartion. 

for the simple hashtag notation, the setting has to be right after the emulator address

https://vAmigaWeb.github.io/

we add each setting with a # like `#setting1=anything` ...

when vAmigaWeb sees a URL like #http... it will stop with the setting processing and starts to load the programm from the given URL.

`AROS=true`
this will boot into AROS without any question when no ROMs installed

`port1=true` or `port2=true`
will connect port1 or port2 (currently only the keyboard)

`navbar=hidden`
which hides the top navbar shortly (2.5 seconds) after loading...

`wide={true|false}` and `display={narrow|standard|wider|overscan|adaptive}`
which control cinematic wide screen and the used display area without saving these to the local preferences ...

`touch=true` set before `port2=true` 
then vAmigaWeb will select a touch joystick in port2, instead of the keyboard

`dark=false` 
starts forces vAmigaWeb to start in light mode, regardless of the saved preferences of the user. This is particulary useful when using the player to embed vAmigaWeb on light themed web pages...

`mouse=true`
puts the mouse into port1, if combined with `touch=true` then a mouse pad for touchscreens is configured instead of a real mouse 

`warpto=2000`
calculates the first 2000 emulation frames as fast as possible ... this is like a fast forward at least on fast computers. you can set an arbitrary value 


https://vamigaweb.github.io/#AROS=true#navbar=hidden#port2=true#warpto=1000#https://vamigaweb.github.io/doc/media/traprunner.adf