# scanline
[Official API](https://github.com/nesbox/tic.computer/wiki/scanline)


## Javascript

``` js
// scanline demo in javascript

var ADDR = 0x3FC0;
var palette = 0;

function addLight() {

  for (i = 0; i < 16; i++) {
 
    for (j = 0; j < 2; j++) {
      poke(ADDR+(i*3)+j, palette);
    }

  palette = palette + 1;

 }	
}

function scanline(scnline) {

  if (scnline % 8 == 0) {	
    addLight();
  }
}

function init() {

  // draw 16 vertical rects with each
  // color of the palette

  for (var i = 0; i < 16; i++) {
    rect(i*15, 0, 15, 240, i);
  }
}

init();

function TIC() {

 palette = 0;

}
```

## TypeScript

```
Coming soon.
```