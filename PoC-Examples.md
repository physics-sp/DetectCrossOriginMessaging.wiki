### Iframe site and receive message from it
```html
<html>
<body>
<script>
    function recvMessage(event){
        msg  = "Message from " + event.origin;
        msg += "Containing : " + JSON.stringify(event.data);
        alert(msg);
    }
    window.addEventListener("message", recvMessage);
</script>
<iframe src="https://www.example.com/"></iframe>
</body>
</html>
```