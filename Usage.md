To use Convertis in your NodeJS application you need to first [Install](https://github.com/mmcarlsson/convertis/wiki/Installation) it.
Then you require it in your code and create an instance of it.

```javascript
var Convertis = require("convertis");
var c = new Convertis();
```
You can now access all the convert functions like this

```javascript
c.degree(10,"C","Fahrenheit");
c.weight(35, "ounces", "lb");
c.measurements(10, "cm", "inches");
```

