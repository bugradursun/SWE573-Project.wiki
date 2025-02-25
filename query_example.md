'''sql
SELECT ?PersonALabel ?occupationLabel WHERE {
  ?PersonA wdt:P569 "2000-01-01"^^xsd:dateTime.
  ?PersonA wdt:P106 ?occupation.
  SERVICE wikibase:label { 
    bd:serviceParam wikibase:language "en". 
  }
} LIMIT 10
'''