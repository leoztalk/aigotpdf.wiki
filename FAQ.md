# FAQ
### How to check the presence of signing capability

The easiest way is to use the debug() method like below
````
<html>
<body>
     <script src="./aigotpdf.js"></script>

     <p id="p1"></p>
     <a href="https://leoztalk.github.io/aigotpdf/" id="a1"></a>

     <script>
          window.aigotpdf.debug().then(
                function(response) {
                     if (response.indexOf("No implementation") > -1) {
                          document.getElementById("p1").innerHTML = 
                          "The signing plugin is not installed or enabled.<br> For more detailed instructions, see";
                          document.getElementById("a1").innerHTML = "https://leoztalk.github.io/aigotpdf";
                     }
                },
                function (err) {
                     document.getElementById("p1").innerHTML = "The signing plugin is not installed or enabled.<br> See detailed instructions";
                     document.getElementById("a1").innerHTML = "https://leoztalk.github.io/aigotpdf";
                }
          );
     </script>
</body>
</html>
````
See https://leoztalk.github.io/aigotpdf/demo.html for a more comprehensive example of the library use.