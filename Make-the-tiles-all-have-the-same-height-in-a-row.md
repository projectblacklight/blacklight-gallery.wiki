Add this to your `application.css.scss`:

```scss
#documents.row.gallery {
  display: block;
  display: -moz-box;
  display: -ms-flexbox;
  display: flex;

  .document {
    display: flex;
    flex: none;
    align-items: stretch;
    .thumbnail {
      width: 100%
    }
  }
}
```

To achieve this result: 

![Example of blacklight-gallery with this style applied.](https://cloud.githubusercontent.com/assets/92044/4067806/e80576e2-2e31-11e4-986f-f825310ef884.png)
