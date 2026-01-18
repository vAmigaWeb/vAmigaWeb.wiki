
[[scripting support for simple tasks|action-sequence_script]]

# Scripting Complex Controls in vAmigaWeb

In the previous chapter,  
[Scripting Support for Simple Tasks](action-sequence_script),  
you learned how to trigger sequences of keyboard presses and joystick actions using **Action Sequence Script**. With that approach, you could build features like an auto-fire button or bind complex actions to a single key.

In this chapter, we take things to the **next level**.

Instead of just triggering predefined sequences, we want to **react dynamically** to what is happening inside the emulator—for example, responding automatically to the movement of sprites on the screen.

For this level of control, we need a more powerful language: **JavaScript**.

---

## Why JavaScript?

Pure JavaScript allows you to:

- React to emulator state in real time  
- Read sprite positions
- Implement logic, conditions, and loops
- Build AI-like behavior or advanced control schemes

This makes JavaScript the ideal choice for **complex controls and automation**.

---

## API Reference

vAmigaWeb exposes a small but powerful API to JavaScript scripts.

### Sprite Position

```javascript
function sprite_xpos(0..7)
````

Returns the current **X position** of the selected sprite.

```javascript
function sprite_ypos(0..7)
```

Returns the current **Y position** of the selected sprite.

---

### Script State

```javascript
function not_stopped(this_id)
```

Returns whether the user has requested the script to stop.

---

### Port Ownership

```javascript
// Gives exclusive control of the port so that signals do not mix
function set_port_owner(
  1..2,
  PORT_ACCESSOR.MANUAL or PORT_ACCESSOR.BOT
); // returns previous port owner
```

This function allows a script to take **exclusive control** over a joystick port, preventing manual input from interfering with scripted behavior.

---

## Template for a Game Loop

A common pattern is a loop that runs until the user presses the action button again.

```javascript
// Repeats actions until the action button is pressed again
while (still_active())
{
  // Perform some action
  await action("A=>500ms"); // presses keyboard 'A' and waits 500 ms
}
```

---

## Reacting to Emulator State

The following example shows a script that **automatically pauses execution** when the emulator is paused:

```javascript
while (still_active())
{
  if (is_running())
  {
    await action(`'${this_id}'`);
  }
  await action("500ms");
}
```

Instead of typing the letter `A` on the Amiga screen, this script outputs the **ID of the action button**.
You can, of course, replace this with any actions you like.

> A script is considered `still_active()` as long as the corresponding action button is visibly **red**.

---

## ⚠️ Important: Cooperative Multitasking

**All scripts run in parallel.**

This might sound surprising, since JavaScript is single-threaded—but the behavior is similar to **cooperative multitasking** used in early computer systems.

### What does this mean?

* Each script must **voluntarily yield control**
* If one script runs endlessly without yielding, it will:

  * Block other scripts
  * Freeze the browser
  * Stall the emulator

### How to Yield Control

You must regularly suspend execution using either:

```javascript
await action("20ms");
```

or:

```javascript
await sleep(20);
```

This ensures your script behaves well and allows other scripts to run.

---

## Complete Example

The following example demonstrates a more advanced script that:

* Reads sprite positions
* Runs a movement strategy
* Aims and fires automatically
* Stops cleanly when requested

```javascript
var x = sprite_xpos(1);
var y = sprite_ypos(1);

while (not_stopped(this_id))
{
  console.log('------ ' + x + ' ' + sprite_xpos(1));

  await my_move_strategy1(1);
  await my_aim_and_shoot(1);

  console.log('------ ' + x + ' ' + sprite_xpos(1));
}

async function my_move_strategy1(port)
{
  await action("j" + port + "right1=>850ms");
  await action("j" + port + "right0=>800ms");
  await action("j" + port + "left1=>450ms");
  await action("j" + port + "left0=>800ms");
}

async function my_aim_and_shoot(port)
{
  await action("j" + port + "fire1=>j" + port + "left1");
  await action("300ms");
  await action("j" + port + "left0=>j" + port + "fire0");
}

alert('finished the script');
```

---

## Summary

With JavaScript scripting in vAmigaWeb, you can:

* Read live emulator state (sprites, ports, runtime state)
* Implement game loops and strategies
* Combine logic with Action Sequence Scripts
* Build intelligent, automated control systems
* Create AI-like behavior for games

This opens the door to **powerful, dynamic, and highly customizable controls** far beyond simple key or joystick macros.

