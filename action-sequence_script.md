scripting in vAmigaWeb can be expressed in two different languages. In [[javascript for more complex scenarios|javascript]] and in _action-sequence-script_ a script language specifically designed for the basic needs. 

If you don't like to bother with this simple script language and want directly get to the real complex javascript language then you should know that you can always write action-sequence-script in javascript too. 

You do can this `action("...put some action script in here...")`

e.g. javascript fire on joystick1 for 100ms expressed with a action-sequence-script call 
```javascript
  action('j1fire1=>100ms=>j1fire0'); 
```

This chapter is about the simpler action-sequence-script.

### a single keyboard key action 
simulates a keyboard press, 
for example `B` for drop a bomb in a game

### a char sequence action 
enclosed in single quotes like 'I am an Amiga' 

### joystick controller action
 `j<number><direction><press/release>`

number = 1 or 2
direction = up, down, left, right
press/release = 1/0 

for example moving joystick2 right/up for one second
`j2right1=>j2up1=>1000ms=>j2right0=>j2up0`

for example fire and down:  
`j1fire1`, `j1down1` followed somewhen by a `j1down0` 


### time delay action
`<number>ms` 

for example 

`1000ms` for delaying 1 second

### you can chain actions together with the => operator
examples:

`j1fire1=>100ms=>j1fire0`




### precise control e.g. process correctly the touchstart/touchend of an action button 
when the action buttons are locked via the settings dialog then vc64web can behave more precisly to the users actions. That is when touching an action button the script is immediatly started and when lifting the finger from the action button this is registered too ... This all does not work when the actionbuttons are not locked, because they have to detect the dragging and haptic touch (long press) gestures then. 

in locked mode you can for example simulate correctly a left flipper key in pinball dreams with an action button with the following script

pressAltLeft=>await_action_button_released=>releaseAltLeft

immediately when a touch on the action button starts the script is called which triggers the left Alt key press and then it waits until the user is lifting the finger from it. At the end the left Alt key is released.


### simple loops
simple loops are expressed in this way: 

`loop5{j1fire1=>100ms=>j1fire0=>150ms}` 

the number directly after the keyword loop expresses how often the loop has to be repeated

the following script will wait 3 seconds and emit F keyboard press and a joystick1 fire press for 5 times

`3000ms=>loop5{'F'=>j1fire1=>100ms=>j1fire0=>150ms}`

of course this is a rather nonesense sequence of actions but it should give you the idea of how things work...

Now you should be able to create an auto fire button and which triggers on a certain keypress.  
