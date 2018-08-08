The following resource data snippet accurately models a "same as" relationship using the new LR Paradata Specification 1.0:

```javascript
{
    "activity": {
        "actor": "Austin Montoya",
        "object": {
            "id": "http://www.google.com",
            "objectType": "resource"
        },
        "content": "Austin Montoya asserts http://www.google.com is identical to http://www.yahoo.com",
        "verb": "same as",
        "related": [
            {
                "object": {
                    "id": "http://www.yahoo.com",
                    "objectType": "resource"
                }
            }
        ]
    }
}
```
