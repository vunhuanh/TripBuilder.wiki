## Get list of users
```
$.ajax({
  type: "GET",
  url: "http://localhost/tripbuilder/api/getusers",
  dataType: 'json',
  success: function(data){
    console.log(data)
  }
});
```

## Make a new trip
```
$.ajax({
  type: "POST",
  url: "http://localhost/tripbuilder/api/trip_new",
  data: "user=test2&ftype=One-way&src=Amsterdam Airport Schiphol&dst=Dubai International Airport",
  dataType: 'json',
  success: function(data){
    console.log(data)
  }
});
```