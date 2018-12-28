var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8081/DongXanh/lookupCaptureProductAction?search_product=Abatimec",
  "method": "GET",
  "headers": {}
}

$.ajax(settings).done(function (response) {
  console.log(response);
});