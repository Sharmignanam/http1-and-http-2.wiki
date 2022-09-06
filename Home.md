#  Welcome to the http1-and-http-2 

<html>
<body>
<!--StartFragment-->

HTTP: Hyper Text Transfer Protocol

HTTP 1 works on the textual format. HTTP 2 works on the binary protocol.

HTTP 1 is head of line blocking that blocks all the requests behind it until it doesn’t get its all resources. HTTP 2 allows multiplexing so one TCP (Transmission Control Protocol) connection is required for multiple requests.

HTTP 1 uses requests resource Inlining for use getting multiple pages. HTTP 2 uses PUSH frame by server that collects all multiple pages

HTTP 1 compresses data by itself. HTTP 2 uses HPACK for data compression.

<!--EndFragment-->
</body>
</html>