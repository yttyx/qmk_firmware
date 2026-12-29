# Overview

This layout is based on the mirror variant of Balance 12 [created by Sasha Viminitz](https://mathematicalmulticore.wordpress.com/the-keyboard-layout-project/).

## To build

```
qmk compile -kb planck/rev6 -km yttyx
```

## To flash

```
qmk flash -kb planck/rev6 -km yttyx
```

## Layers

### Balance 12 (BA) layer
![Base layer](./images/balance-12-(ba)-layer.png)

### Numeric/Punctuation (NP) layer
![Numeric/Punctuation layer](./images/numeric-punctuation-(np)-layer.png)

### Function/Cursor (FC) layer
![Function/Cursor layer](./images/function-cursor-(fc)-layer.png)

### Stenography (ST) layer
![Stenography layer](./images/steno-(st)-layer.png)

### Shavian (SH) layer
![Shavian layer](./images/shavian-(sh)-layer.png)

Note: Not a QMK layer. Only available when running [stenosys](https://github.com/yttyx/stenosys) on Linux, which converts keypresses from the Balance 12 (BA) layer to Shavian characters.

### Composite view
![Composite](./images/composite.png)

### Keyboard
Planck with G20 keycaps
![Keyboard](./images/planck-keyboard.jpg)
