<h1>第五周筆記</h1>
<h2>My First JavaScript</h2>

```html

<!DOCTYPE html>
<html>
<body>

<h2>My First JavaScript</h2>

<button type="button"
onclick="document.getElementById('demo').innerHTML = Date()">
Click me to display Date and Time.</button>

<p id="demo"></p>

</body>
</html> 

```

<h2>安裝Deno</h2>

```html

https://deno.land/manual/getting_started/installation?fbclid=IwAR0pzD5hFOP1Znday_-W5zauqSoZuPqafqVGydbooBRvkCy726kfU6udnNY

```

<h2>JavaScript Introduction</h2>

```html

<!DOCTYPE html>
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p id="demo">JavaScript can change HTML content.</p>

<button type="button" onclick="document.getElementById('demo').innerHTML = 'Hello JavaScript!'">Click Me!</button>

</body>
</html>

```

<h2>JavaScript Can Change HTML Attribute Values</h2>

```html

<!DOCTYPE html>
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p>JavaScript can change HTML attribute values.</p>

<p>In this case JavaScript changes the value of the src (source) attribute of an image.</p>

<button onclick="document.getElementById('myImage').src='pic_bulbon.gif'">Turn on the light</button>

<img id="myImage" src="pic_bulboff.gif" style="width:100px">

<button onclick="document.getElementById('myImage').src='pic_bulboff.gif'">Turn off the light</button>

</body>
</html>

```

---

[home](https://github.com/Sakura01210/wp109b/wiki)