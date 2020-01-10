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
</body>
</html>


```