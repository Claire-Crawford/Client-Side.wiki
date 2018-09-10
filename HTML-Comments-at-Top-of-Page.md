# Before you comment

### Best practices require that the first line be the doctype.
``` html
  <!DOCTYPE html>
```

* Linux programs expect the first line to be the doctype.
* Old IE will jump into Quirks Mode if comments appear before the doctype.
* My Go programs expect it to be the first line of a valid HTML file.
* Old programmers expect it to be the first line.

# Where you comment

### Browsers start by loading the first 1K of the file and looking for 
``` html
  <meta charset="utf-8" />
```
* If it does not see it, it may use the locale settings 
* or misinterpret a Unicode symbol. 

So I recommend placing your comments after this line.

# What to comment

### You should have the filename, copyright notice, author, date, for, and description.
```html
<!doctype html>
<html lang="en-US">

<head profile="http://www.w3.org/2005/10/profile">
  <meta charset="utf-8">
  <!----------------------------------------------------------->
  <!-- Filename:  'Client-Side/HW02/index.html'              -->
  <!--                                                       -->
  <!-- Copyright © 2018 CherylCrawford. All Rights Reserved. -->
  <!-- Use of this source code is governed by an MIT License -->
  <!-- (MIT) that can be found in the LICENSE file.          -->
  <!--                                                       -->
  <!-- By:  Sherrie Teague                                   -->
  <!-- On:  Sept 1, 2018                                     -->
  <!-- For: Web Client-Side Programming - HW02               -->
  <!----------------------------------------------------------->

  <!-- For this assignment we will create a simple web application
   to convert Fahrenheit to Celsius. We will not worry with complex
   data validation or HTML forms. We will use dialog boxes and simple
   validation. The goal of the assignment is to become comfortable
   with basic JavaScript -->

  <title>Convert Fahrenheit to Celsius</title>
  <meta name="description"
        content="School Assignment. Convert Fahrenheit to Celsius using prompt box and alert box.">
  <meta name="author" content="Sherrie Teague">
  <meta name="robots" content="noindex, nofollow">
  <meta name=viewport content="width=device-width, initial-scale=1">
  <link href="sherrie.css" rel="stylesheet" />

</head>

```
This example complies with the Davsk℠ HTML Style Guide. 

The MIT license is one of the more popular license on GitHub. Davsk℠ uses the ISC License, Dasa.cc uses the BSD-2 clause license. Your license is your personal choice. You may wish to consult with your own family attorney for specific legal advice.

***

@comaldave