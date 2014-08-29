```scss
#documents.row.gallery {
  display: block;
  display: -moz-box;
  display: -ms-flexbox;
  display: flex;

  .document {
    display: flex;
    flex: none;
    .thumbnail {
      &> a {
        display: block;
        height: 80px;
        color: green;
      }
      .caption {
        height: 160px;
        overflow: hidden;
        dl.document-metadata {
          margin-bottom: 0;
        }
      }
      width: 100%;
      padding-bottom: 10px;
    }
  }
}
```

Produces this result: 
![Example of all tiles having a consistent height.](https://cloud.githubusercontent.com/assets/92044/4092807/d17267e0-2f95-11e4-8ff9-8493c6533831.png)