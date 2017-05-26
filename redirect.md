```html
<!DOCTYPE html>
<html>
<head>
  <script>
    var hash = (window.location.hash || '').trim();
    console.debug("hash=[" +hash+ "]");
    var targetBase = '/ont_tmp3/';
    var location;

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
      location = targetBase;
    }
    else if (hash.startsWith('#so')) {
      location = targetBase + '#/so' + hash.substring(3);
    }
    else if (hash.startsWith('#st')) {
      location = targetBase + '#/st' + hash.substring(3);
    }
    else if (hash === '#rx') {
      location = targetBase + '#/rx';
    }
    else if (hash === '#__test') {
      // do not redirect.
    }
    else if (hash.startsWith('#')) {
      location = targetBase + '?uri=' + hash.substring(1);
    }
    else {
      location = targetBase + '?uri=' + hash;
    }
    window.location = location;
  </script>
</head>
<body>
</body>
</html>
```
