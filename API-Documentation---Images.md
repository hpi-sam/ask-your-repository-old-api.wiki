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
### Save a new Image
To save a new image via ESRA we provide the following route:

```
POST /images
Headers: {
  "Content-Type": multipart/form-data
}
+
<image as blob>
```
If you want to implement a request like this, keywords to google for are: mutlipart, form-data, file upload, image upload, file blob.

The response will look something like this:
```JSON
{
    "id": "12345",
    "path": "files.askir.me/asdf.png"
}
```

### Error Handling

If anything goes wrong during your request, ESRA will respond with an HTTP error code as accurately as possible. In addition, it will respond with a JSON Object like this listing all the error messages it could think of, sorted descending by importance:
```JSON
{
  "messages" : [
    "message1", "message2"
  ]
}
``
