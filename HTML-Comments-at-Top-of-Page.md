# Before you comment

Best practices require that the first line be the doctype.
    `<!DOCTYPE html>`
Linux programs expect the first line to be the doctype and IE will jump into Quirks Mode if comments appear before the doctype.

# Where you comment

Browsers start by loading the first 1K of the file and looking for `<meta charset="utf-8" />` and if it does not see it, it may use the locale settings or misinterpret a Unicode symbol. So I recommend placing you comments after this line.

# What to comment

You should have the filename, copyright notice, author, date, for, and description.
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