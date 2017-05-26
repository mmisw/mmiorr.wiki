```html
<!DOCTYPE html>
<html>
<head>
  <!--   See https://github.com/mmisw/mmiorr/wiki   -->
  <script>
    var hash = (window.location.hash || '').trim();
    console.debug("hash=[" +hash+ "]");

    var newLocation = '/ont/';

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

    // console.debug("newLocation=[" +newLocation+ "]");
    if (newLocation) {
      window.location = newLocation;
    }
  </script>
  <noscript>
   <div style="font-family: monospace;width:100%;text-align:center">
     <div style="color:gray">
       (Automatic redirection not performed because Javascript is disabled.)
     </div>
     <br><br>
     <div style="font-size:large">
       Please note:
       <br><br>
       As of MMI ORR version 3, the end-user facing portal
       <br>
       itself is also dispatched from <a href="http://mmisw.org/ont">mmisw.org/ont</a>
       <br><br>
       (previously from mmisw.org/orr).
       <br><br>
       Please update any /orr-based bookmarks you may have.
      </div>
    </div>
  </noscript>
</head>
<body>
</body>
</html>
```
