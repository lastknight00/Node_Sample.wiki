#F
##formidable
###formiable.IncommingForm()
multipart/form-data 데이터를 전달받아 처리할 객체를 만든다.
```javascript
var form = new formidable.IncomingForm();
```
###formidable.parse(req, function(err, fields, files))
request객체로부터 multipart/form-data를 받아들여, 에러, 필드(input), 파일객체들을 전달받아 callback 함수를 수행한다.
```javascript
form.parse(req, function(err, fields, files) {
	console.log(fields);
	console.log(files);
	res.end('upload complete');
});
```
###formidable.on('event',function())
multipart/form-data 데이터가 전달될 때 그에 맞는 이벤트가 호출되고, callback 함수를 호출한다.
* file<br>
-param : field, value<br>
-파일이 아닌 일반 form 데이터가 전달 될 때 element의 name과 value가 전달된다.<br>
```javascript
form.on('file', function(name, file) {
	console.log(name);
	console.log(file);
});
```
* field<br>
-param : name, file<br>
-파일이 전달 될 때 element의 name과 file 정보를 담은 객체가 전달된다.<br>
```javascript
form.on('field', function(field, value) {
	console.log(field);
	console.log(value);
});
```
* progress<br>
-param : byteReceived, bytesExpected<br>
파일을 읽어들이면서 받아들인 byte 수, 파일의 전체 byte수를 전달한다.<br>
```javascript
form.on('progress', function(bytesReceived, bytesExcepted) {
	var percent = Math.floor(bytesReceived / bytesExcepted * 100);
	console.log(percent);
});
```
* end<br>
전송이 끝나면 이벤트를 발생한다.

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
#N
##nimble
###nimble.series([function(callback),...])
series 함수의 파라미터로 받은 함수 배열들을 순차적으로(동기식) 처리한다.(함수 수행 도중 callback(true)를 호출하면 수행중인 함수까지만 수행하고 다음 함수가 수행되지 않는다.(공식 문서가 아님. 실험을 통한 결과이므로 실제 의도와 다를 수 있음)
```javascript
var flow = require('nimble');
flow.series([
	function(callback){
		setTimeout(function(){
			console.log('I execute first.');
			callback();
		},1000);
	},
	function(callback){
		setTimeout(function(){
			console.log('I execute next.');
			callback(true);
			console.log('aaa');
		},500);
	},
	function(callback){
		setTimeout(function(){
			console.log('I execute last.');
			callback();
		},100);
	}
]);
```
###nimble.parallel([function(callback),...])
series 함수의 파라미터로 받은 함수 배열들을 병렬로(동시에) 처리한다.(callback이 왜 있는지 모르겠음)
```javascript
var flow = require('nimble');
flow.parallel([
	function(callback){
		setTimeout(function(){
			console.log('I execute first.');
			callback(true);
		},1000);
	},
	function(callback){
		setTimeout(function(){
			console.log('I execute next.');
			callback(true);
		},500);
	},
	function(callback){
		setTimeout(function(){
			console.log('I execute last.');
			callback();
		},100);
	}
]);
```
parallel과 series를 이용하여 다수의 선작업이 모두 종료된 후 후처리를 하도록 구현할 수 있다.
```javascript
var flow = require('nimble');
var exec = require('child_process').exec;

function downloadNodeVersion(version, destination, callback) {
	var url = 'http://nodejs.org/dist/node-v' + version + '.tar.gz';
	var filepath = destination + '/' + version + '.tgz';
	exec('curl ' + url + ' >' + filepath, callback);
}

flow.series([
    function(callback) {
    	flow.parallel([
    	    function(callback) {
    	    	console.log('Downloading Node v0.4.6...');
    	    	downloadNodeVersion('0.4.6', '/tmp', callback);
    	    },
    	    function(callback) {
    	    	console.log('Downloading Node v0.4.7...');
    	    	downloadNodeVersion('0.4.7', '/tmp', callback);
    	    }
    	], callback);
    },
    function(callback) {
    	console.log('Creating archive of downloaded files...');
    	exec('tar cvf node_distros.tar /tmp/0.4.6.tgz /tmp/0.4.7.tgz',
    			function(error, stdout, stderr) {
    		console.log('All done!');
    		callback();
    	});
    }
]);
```
#Q
##querystring
###querystring.parse(str)
URL을 통해 전달받은 string을 map(key, value쌍) 형태로 반환한다.
```javascript
body = 'item=take+ferrets+to+the+vet';
var obj = qs.parse(body);//[item : 'take ferrets to the vet']으로 반환된다.
items.push(obj.item);
show(res);
```
