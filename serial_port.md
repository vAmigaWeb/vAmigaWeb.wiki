vAmigaWeb features a virtual serial data RS232 cable that can be used to establish a communication link via the Amigas serial port.

# using direct API 

use this API when the code which you are going to write lives in the same window as vAmigaWeb … for example if you write javascript snippets within vAmigaWeb action buttons. 

###  receive data

```javascript
let my_own_receive_buffer="";
set_serial_port_out_handler((raw_data) => {
 //transform the raw data to a string
 let char = String.fromCharCode( raw_data & 0xff );
 //do what you want with that character
 my_own_receive_buffer += char;
});
```


### send data

```javascript
wasm_write_string_to_ser(“hello can you hear me ?”);
   
wasm_write_byte_to_ser(0x03); //CTRL-C

wasm_write_bytes_to_ser(uint8_byte_array_buffer);
```


# using a message queue 

You will need this indirect API when your code lives in another window e.g. your code lives in your own web page which is embedding the [[vAmigaWeb player|vAmigaWeb_player]] component.


### receive data

```javascript
//the following lines of code demonstrate how to receive serial data from the Amiga
let out_buffer="";
window.addEventListener('message', event => {
    if(event.data.msg == 'serial_port_out')
    {
        let byte_from_amiga=event.data.value;
        out_buffer+=String.fromCharCode( byte_from_amiga & 0xff );

        if(out_buffer.length>80)
        {
            console.log(out_buffer);
            out_buffer="";
        }
    }
});
```

### send data 

```javascript
    //get the vAmigaWeb iFrame window
    let vAmigaWeb_window=document.getElementById("vAmigaWeb").contentWindow;

    //data that should be written into the serial port
    let text_data="sending text";

    //send the data to the serial port of vAmigaWeb
    vAmigaWeb_window.postMessage({cmd:"ser:", text: text_data}, "*");

    //single bytes
    let byte_buffer=(new TextEncoder()).encode(" sending single bytes");
    for(let b of byte_buffer)
        vAmigaWeb_window.postMessage({cmd:"ser:", byte: b}, "*");

    //bytebuffer
    let complete_buffer=(new TextEncoder()).encode(" sending a byte array");
    vAmigaWeb_window.postMessage({cmd:"ser:", bytes: complete_buffer}, "*");

```


# More readings 

the issue which requested this feature gives some insights on how to use it

- https://github.com/vAmigaWeb/vAmigaWeb/issues/154 

some info about the original vAmiga nullmodem cable feature

- https://dirkwhoffmann.github.io/vAmiga/docs/HowTo/NullModemCable.html 
