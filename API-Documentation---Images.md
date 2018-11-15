### Retrieve Images
To retrieve images via ESRA we provide the following route:

```
GET /images
{
"search_term": "your fancy search term here"
}
```

The response will look something like this:
```JSON
{ "images":
  [{
    "id": "12345",
    "url": "files.askir.me/asdf.png"
  }]
}
```

