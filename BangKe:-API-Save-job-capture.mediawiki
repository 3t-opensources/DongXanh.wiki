var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8080/DongXanh/saveJobCaptureAction",
  "method": "POST",
  "headers": {
    "content-type": "application/json",
    "cache-control": "no-cache",
    "postman-token": "ab482859-e8cd-b2fb-a969-be7dc6db375f"
  },
  "processData": false,
  "data": "{
  "invoice_data": {
    "id": 1,
    "management_id": 10,
    "invoice_type_id": 1,
    "invoice_type": "invoice type",
    "customer_id": 0,
    "customer_name": "cus name",
    "invoice_name": "invoice name",
    "customer_id_level1": 0,
    "customer_name_level1": "cus1 name",
    "user_id": 0,
    "user_name": "typist name",
    "date_company_received": "2018-12-23T22:02:09",
    "date_product_received": "2018-12-23T22:02:09",
    "date_sent_late": 0,
    "notes": "note",
    "product_ids": "1`2`3`",
    "product_names": "A`B`C`",
    "total_boxs": "10`5`5`",
    "quantitys": "10`1`1`",
    "total_prices": "100`5`5`",
    "sum_total_price": 0
  }
}"
}

$.ajax(settings).done(function (response) {
  console.log(response);
});