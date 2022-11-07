normally the vAmigaWeb emulator fetches its AROS kickstart rom replacement automatically. For a lot of amiga programs this replacement is not compatible. Although the rom-dialog UI is a way that lets the user manually choose his own kickstart roms. Regarding compatibility there could be situations where you want your embedded vAmigaWeb player to automatically preload with your own specific set of kickstart roms.

so this chapter explains how to preload the emulator with your own specific kickstart roms ... 

In case you have not yet read the chapter [[using the web player for embedding and controlling vAmigaWeb inside another webpage|vAmigaWeb_player]]. You should read that one first before continue reading here.
 
### preloading a kickstart from a same site origin or cross site origin with enabled CORS response headers is easy ... 
you just specfiy your disk media in the url param and kickstart in the kickstart_rom_url param like so 
```javascript
let config={
  url:'./test2.adf', 
  kickstart_rom_url:'./roms/kick2.rom' 
}; 
vAmigaWeb_player.load(this,encodeURIComponent(JSON.stringify(config)));
```

### lets get the job done cross site without CORS

in case we are cross site and can not set CORS headers we do it like in the chapter before with "iFrame ressource injection technology" IFRIT


you can preload from `url` or you can preload the kickstart rom as `base64 encoded strings`

lets go with url param first

### step1 define the player to preload these system roms files into the sockets of the vAmigaWeb

you do this with 
```javascript
vAmigaWeb_player.samesite_file={
   kickstart_rom_url:'./roms/kick2.rom',
   url:'./test2.adf',name:'my_demo.adf'
};
```

also we preconfig 
* to not show dialogs when no rom has been loaded yet
* to hide the navbar menu
* make vAmigaWeb not trying to load any kickstart from the local storage, but instead wait for kick injection

with

```javascript
let config={
    AROS:false,
    wait_for_kickstart_injection:true,
    navbar:false,
    wide:true, border:false
}; 
```


here is the complete code for loading cross site without CORS

```html
<div>
        <img style="width:100%" src="https://vc64web.github.io/doc/images/wolfling.gif" 
            ontouchstart="touched=true"
            onclick="
            vAmigaWeb_player.samesite_file={
                kickstart_rom_url:'./roms/kick2.rom',
                url:'./test2.adf',name:'my_demo.adf'
            };
            let touch=(typeof touched!='undefined')?touched:false;touched=false;
            let config={
                touch:touch,
                AROS:false,
                wait_for_kickstart_injection:true,
                navbar:false,
                wide:true,
                border:false,
                port2:true,
            }; 
            vAmigaWeb_player.load(this,encodeURIComponent(JSON.stringify(config)));
            return false;"		
        />

</div>
```




### If you like to use base64 encoded roms inside your html page follow this way

first define the variables which hold the base64 encoded roms

like so 

```html
<script>
  kickstart_base64_encoded='l6q...g=='; //the bas64 string has been shortened
  ...
</script>
```

and then you use them in the `samesite_file` of the vAmigaWeb_player before the load command

```javascript
vAmigaWeb_player.samesite_file={
  kickstart_rom_base64:kickstart_base64_encoded,
  ...
};
```


maybe you like to see the next chapter ? We like to talk with the emulator ....

[[send scripts into the emulator via the webplayer|vc64webplayer_advanced_scripting]]

