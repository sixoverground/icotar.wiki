<p align="center"><img src="https://icotar.com/static/images/logo.png"></p>
<h1 align="center">Icotar</h1>

## Colorful Initials Avatars (NEW!)
[[Go to main documentation|home]] 

<p align="center">
  <img src="https://icotar.com/initials/Craig%20Phares.png?s=40">
  <img src="https://icotar.com/initials/Jake%20Sully.png?s=40">
  <img src="https://icotar.com/initials/Neytiri.png?s=40">
</p>

Generate colorful, customizable initials for any name on the fly!

## How to Use Initials Avatars
Initials images may be requested just like regular Icotar images.

#### Base Request
The most basic initials image request URL looks like this:
```
https://icotar.com/initials/:name
```
Where `:name` is replaced with any name you like. Remember that spaces will become URL encoded. But **don't** use any sensitive or personal data here! For example, here is a base URL:
```
https://icotar.com/initials/Jake%20Sully
```
<img src="https://icotar.com/initials/Jake%20Sully" width="80" height="80">

#### File Types
All initials avatars are served as SVG files by default. If you require a **file-type extension** then you can add an optional `.svg` extension to that URL:
```
https://icotar.com/initials/Jake%20Sully.svg
```
Icotar initials avatars also support PNG files:
```
https://icotar.com/initials/Jake%20Sully.png
```

#### Size
By default, PNG images are presented at 80px by 80px if no size parameter is supplied. You may request a specific image size, which will be dynamically delivered from Icotar by using the `s=` or `size=` parameter and passing a single pixel dimension (since Icotars are square):
```
https://icotar.com/initials/Jake%20Sully.png?s=200
```
![Jake Sully](https://icotar.com/initials/Jake%20Sully.png?s=20 "Jake Sully")
![Jake Sully](https://icotar.com/initials/Jake%20Sully.png?s=80 "Jake Sully")
![Jake Sully](https://icotar.com/initials/Jake%20Sully.png?s=150 "Jake Sully")

You may request images anywhere from **1px up to 1024px**.

#### Background Color
By default, the background color will be randomly determined by the name provided to Icotar. If you want to specify a background color, use the `bg=` parameter and pass a hexadecimal color value (without the #):
```
https://icotar.com/initials/Jake%20Sully.png?bg=e91e63
```
<img src="https://icotar.com/initials/Jake%20Sully?bg=e91e63" width="80" height="80">

#### Text color
By default, the text color will be set to white. If you want to specify a text color, use the `fg=` parameter and pass a hexadecimal color value (without the #):
```
https://icotar.com/initials/Jake%20Sully.png?fg=000051
```
<img src="https://icotar.com/initials/Jake%20Sully?fg=000051" width="80" height="80">

#### Secure Requests
All URL requests should start with HTTPS.