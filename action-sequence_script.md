# vAmigaWeb Scripting Guide  
## Action Sequence Script

vAmigaWeb supports scripting in **two different languages**:

- **[[write Actions in Javascript|javascript]]** – for complex or advanced scenarios  
- **Action Sequence Script** – a lightweight script language designed for basic and common use cases

If you prefer to skip the simpler script language and work directly with JavaScript, you can still **embed Action Sequence Script inside JavaScript** at any time.

Example:

```javascript
action("...put some action sequence script here...");
````

### JavaScript example

Fire joystick 1 for 100 ms using an Action Sequence Script call:

```javascript
action('j1fire1=>100ms=>j1fire0');
```

This document focuses on the **Action Sequence Script**, the simpler and more concise option.

---

## Basic Action Types

### 1. Single Keyboard Key Action

Simulates a single key press and the release event (shortly after the key press).

Example:
Press `B` to drop a bomb in a game:

```
B
```

---

### 2. Character Sequence Action

Simulates typing a sequence of characters.
Character sequences must be enclosed in **single quotes**.

Example:

```
'I am an Amiga'
```

---

### 3. Joystick Controller Action

Joystick actions follow this format:

```
j<number><direction><press/release>
```

**Parameters:**

* `number` → `1` or `2` (joystick number)
* `direction` → `up`, `down`, `left`, `right`, `fire`
* `press/release` → `1` (press) or `0` (release)

#### Examples

Move joystick 2 right and up for one second:

```
j2right1=>j2up1=>1000ms=>j2right0=>j2up0
```

Fire and move down (release must happen later):

```
j1fire1=>j1down1
```

Followed at some point by:

```
j1down0
```

---

### 4. Time Delay Action

Delays execution for a specific time.

Format:

```
<number>ms
```

Example:
Wait for 1 second:

```
1000ms
```

---

## Chaining Actions

Actions can be chained together using the `=>` operator.

Example:

```
j1fire1=>100ms=>j1fire0
```

This presses the fire button, waits 100 ms, and releases it.

---

## Precise Control with Action Buttons

For precise handling of `touchstart` and `touchend` events on action buttons, **action buttons must be locked** in the settings dialog.

When locked:

* The script starts immediately when the button is touched
* Releasing the button is detected accurately

When unlocked:

* Dragging and long-press gestures must be detected
* Precise press/release control is not possible

### Example: Pinball Flipper Control

To correctly simulate the **left flipper** in *Pinball Dreams*:

```
pressAltLeft=>await_action_button_released=>releaseAltLeft
```

**Behavior:**

1. Touching the action button immediately presses the left `Alt` key
2. The script waits until the finger is lifted
3. The `Alt` key is released

---

## Simple Loops

Loops allow repeating a sequence of actions.

### Syntax

```
loop<number>{ action-sequence }
```

The number specifies how many times the loop runs.

### Example

Fire joystick 1 five times:

```
loop5{j1fire1=>100ms=>j1fire0=>150ms}
```

### Combined Example

Wait 3 seconds, then repeat a keyboard and joystick action 5 times:

```
3000ms=>loop5{'F'=>j1fire1=>100ms=>j1fire0=>150ms}
```

While this particular sequence may not be very practical, it demonstrates how timing, keyboard input, joystick input, and loops work together.

---

## Conclusion

With Action Sequence Script, you can:

* Simulate keyboard input
* Control joysticks precisely
* Chain actions with accurate timing
* Create loops for repeated behavior
* Build features like **auto-fire buttons** triggered by a single key or touch

This should give you everything you need to start building powerful yet simple scripts in **vAmigaWeb**.


if action sequence script is too limited and you need something more sophisticated then read **[[write Actions in Javascript|javascript]]**