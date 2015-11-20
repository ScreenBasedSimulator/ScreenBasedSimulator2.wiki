BioGears Server is running on localhost with port 18080. Currently it only contains one patient instance. It takes about two minutes for the patient to converge to its initial state, and the server will start and running.

* Patient Status will be actively send to localhost with port 8081, which is the port currently for hub.
* To give an injection to the patient, construct a http post request to BioGears server. If successful, BioGears server will return "success". Here is an example request written in jQuery. The dose unit is mL and the concentration unit is ug/mL

```
$.ajax({
    type: "POST",
    url: "/patient/injection",
    // The key needs to match your method's input parameter (case-sensitive).
    data: JSON.stringify({drug_name:'Succinylcholine', dose: 200.0, concentration: 12.0}),
    contentType: "application/json; charset=utf-8",
    dataType: "json",
    success: function(data){alert(data);},
    failure: function(errMsg) {
        alert(errMsg);
    }
});
```
Anesthesia Machine with oxygen fraction
```
$.ajax({
    type: "POST",
    url: "http://128.2.7.38:23333/anesthesia_machine",
    // The key needs to match your method's input parameter (case-sensitive).
    data: JSON.stringify({oxygen_fraction:0.5, status: true}), //status could be "true" or "false" 
    contentType: "application/json; charset=utf-8",
    dataType: "json",
    success: function(data){alert(data);},
    failure: function(errMsg) {
        alert(errMsg);
    }
});
```