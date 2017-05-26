```html
<!DOCTYPE html>
<html>
<head>
  <!--   See https://github.com/mmisw/mmiorr/wiki   -->
  <script>
    var hash = (window.location.hash || '').trim();
    console.debug("hash=[" +hash+ "]");

    var newLocation = '/ont_tmp3/';  // change to 'ont/'

    if (!hash || hash === '#'
      || hash === '#admin'
      || hash === '#b'
      || hash === '#bu'
      || hash === '#ba'
      || hash === '#ua'
      || hash === '#login'
      || hash === '#logout'
      || hash === '#voc2rdf'
      || hash === '#vine'
    ) {
      // newLocation = targetBase;
    }
    else if (hash.startsWith('#so')) {
      newLocation += '#/so' + hash.substring(3);
    }
    else if (hash.startsWith('#st')) {
      newLocation += '#/st' + hash.substring(3);
    }
    else if (hash === '#rx') {
      newLocation += '#/rx';
    }
    else if (hash === '#__test') {
      // do not redirect.
    }
    else if (hash.startsWith('#')) {
      newLocation += '?uri=' + hash.substring(1);
    }
    else {
      newLocation += '?uri=' + hash;
    }

    console.debug("newLocation=[" +newLocation+ "]");
    if (newLocation) {
      //--- window.location = newLocation;
    }
  </script>
</head>
<body>
Hello
</body>
</html>
```
