# cls
2	[Official API](https://github.com/nesbox/tic.computer/wiki/cls)
3	
4	
5	## Javascript
6	
7	Example limited to the colors from [0-15].
8	If you use another number (not limit), you will see a special fill pattern.
9	
10	```
11	// cls demo
12	
13	var c = 0;
14	
15	function TIC() {
16	
17	  // Use Up/Down to change color
18	  if (btnp(0) & c < 16) { c = c + 1; }
19	  if (btnp(1) & c > -1) { c = c - 1; }
20	
21	  // Clear with the color
22	  cls(c);
23	
24	  // Make a background for the text
25	  rect(0, 0, 240, 8, 0);
26	
27	  // Ouput a text with function call
28	  print("cls("+c+")  --Use Up/Down to change color");
29	
30	}
31	```
32	
33	## TypeScript
34	```
35	Coming soon.
36	```