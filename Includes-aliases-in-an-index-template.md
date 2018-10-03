## Sets aliases in an index template
Aliasing an index with a name  during index creatation, [ref here](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/indices-templates.html#indices-templates).

```
PUT _template/template_1

{
    "template" : "te*",
    "settings" : {
        "number_of_shards" : 1
    },
    "aliases" : {
        "alias1" : {},
        "alias2" : {
            "filter" : {
                "term" : {"user" : "kimchy" }
            },
            "routing" : "kimchy"
        },
        "{index}-alias" : {} 
    }
}
```

where ```{index}-alias```, the ```{index}``` will be replaced with the actual index name.