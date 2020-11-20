### Semantic module figure
![](https://github.com/NuriaQueralt/CDE-semantic-model/blob/develop/images/sio-model/3_Patient_status_alternative_IRIs_manual.png)

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .


# An example rdf of person's status

:person_ a sio:SIO_000498 ;
  sio:SIO_000228 :role_1 ;
  sio:SIO_000217 :quality_1 . 

:role_1 a obo:OBI_0000093 ;
  sio:SIO_000356 :process_1 .

:process_1 a sio:SIO_000976 ;
  sio:SIO_000229 :output_1 .

:output_1 a obo:OPMI_0000328 ;
  obo:IAO_0000114 obo:OMIT_0027493 .

:quality_1 a sio:SIO_010057 ;
  sio:SIO_000642 :output_1 .


# An example rdf of person's dead date

:person_ a sio:SIO_000498 ;
  sio:SIO_000228 :role_2 ;
  sio:SIO_000217 :quality_2 . 

:role_2 a obo:OBI_0000093;
  sio:SIO_000356 :process_2 .

:process_2 a sio:SIO_000976 ;
  sio:SIO_000229 :output_2 .

:output_2 a obo:OPMI_0000328 ; 
  sio:SIO_000793 :time_measurement_2 ; 
  obo:IAO_0000114 sio:SIO_010059 .

:quality_2 a sio:SIO_010057 ;
  sio:SIO_000642 :output_2 .

:time_measurement_2 a obo:EUPATH_0000150 ; 
  sio:SIO_000300 "2010-06-01"^^xsd:date . 
```

***

### Validation artifacts
#### ShEx

```ShEx

```

***