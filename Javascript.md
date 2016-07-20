#A
#B
##Buffer.byteLength();
Response를 빠르게 보내기 위해 Content-Length를 세팅해주는데 body.length()를 사용하면 String의 길이가 나오게 되어 Byte 길이를 넘겨주지 못하게 된다. 따라서 아래처럼 사용해야 한다.
>    res.setHeader('Content-Length', Buffer.byteLength(body));

#C