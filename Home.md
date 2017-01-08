api/start:

{"server":
   {
    "name":"localhost",
    "port":"8091",
    "bucket":"mybucket",
    "user":"Admin",
    "password":"pass"
   },
 "rules": 
  [
    { 
      "tag_name":"city",
      "source_type":"field",
      "source":"home city",
      "parse_filters":[],
      "output":"value"
     },
     {
      "tag_name":"position",
      "source_type":"field",
      "source":"position desc",
      "parse_filters":["\*java\*", "\*Java\*"],
      "output":"All Java"
     },
     {
      "tag_name":"position",
      "source_type":"field",
      "source":"position desc",
      "parse_filters":["\*developer\*]",
      "output":"All Developers"
     },
     {
      "tag_name":"position",
      "source_type":"field",
      "source":"position desc",
      "parse_filter":["\*developer\*", "\*java\*", "\*Java\*"],
      "output":"Java Developers"
     }
  ]
}