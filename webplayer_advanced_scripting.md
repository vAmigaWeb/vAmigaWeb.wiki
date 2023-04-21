```javascript
vAmigaWeb_player.exec(function, param);

/* example*/
vAmigaWeb_player.exec((t)=>alert(t), 'hello');

/* example param can be undefined so this also works */
vAmigaWeb_player.exec(()=>alert('hello'));

/* taking a snapshot */
vAmigaWeb_player.exec(()=>action('take_snapshot'))

```

you could also add some auto typing like so

```html

<script>
    //triggers the amiga keyboard and writes "abhello!!!!!"
    function autotype(){
        vAmigaWeb_player.exec(()=>action(`a=>b=>'hello'=>loop5{1200ms=>'!'}`));
    }
</script>

<button type="button" onclick="autotype()">exec typing </button>
```

Or joystick rapid pulsing fire action

```javascript

vAmigaWeb_player.exec(
   ()=>action('loop5{j2fire1=>120ms=>j2fire0=>90ms}')
);

```


