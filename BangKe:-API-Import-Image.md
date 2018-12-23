1. Import/upload image su dung ajax port form multipart:

var form = new FormData();
form.append("user_name", "tester1");
form.append("file", "");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8080/DongXanh/importImages2CaptureAction",
  "method": "POST",
  "headers": {},
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
});

2. Import/upload image su dung ajax port body json, image encode base64:

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8080/DongXanh/importImages1CaptureAction",
  "method": "POST",
  "headers": {
    "content-type": "application/json"
  },
  "processData": false,
  "data": "{
	"jobs":[
		{
			"file_name":"new_image_base64.jpg",
			"base64":"oiSG/eAOB3NGpBEAc94plpotJGpXNKHgCYJkbk1zyNj/2Q==",
			"user_name":"ttteo"
		}
	]
}"
}

$.ajax(settings).done(function (response) {
  console.log(response);
});