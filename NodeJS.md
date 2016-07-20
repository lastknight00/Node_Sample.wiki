#F
##fs.stat(path,function(err,stat))
path에 해당하는 파일의 상태를 불러온다.<br>
파일이 없으면 err에 'ENOENT'가 반환되고, 정상인 경우 fs.stats 객체가 반환되고 callback 함수가 호출된다.
```javascript
fs.stat(path, function(err, stat) {
	if(err) {
		if('ENOENT' == err.code) {
			res.statusCode = 404;
			res.end('Not Found');
		} else {
			res.statusCode = 500;
			res.end('Internal Server Error');
		}
	} else {
		res.setHeader('Content-Length', stat.size);
		var stream = fs.createReadStream(path);
		stream.pipe(res);
		stream.on('error', function(err){
			res.statusCode = 500;
			res.end('Internal Server Error');
		});
	}
});
```