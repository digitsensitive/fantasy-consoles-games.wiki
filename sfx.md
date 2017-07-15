# sfx
[Official API](https://github.com/nesbox/tic.computer/wiki/sfx)


## Javascript

``` js
// sfx demo in javascript

var n = 0;
var v = 10;


function TIC() {

  cls();

  // use up or down to change note
  if (btnp(0) & n<95) { n++; }
  if (btnp(1) & n>0) { n--; }
	
  // use left or right to change volume
  if (btnp(2) & v>0) { v--; }
  if (btnp(3) & v<15) { v++; }
	
  // output text
  print("Note: "+n+" --Use Up/Down to change note", 0, 0);
  print("Volume: "+v+" --Use Left/Right to change volume", 0, 10);

  sfx(1, "E#4", -1, 0, v);

}
```

## TypeScript
```
Coming soon.
```