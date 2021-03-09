#Mehrspaltigkeit mit CSS und display flex

[Flexbox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
```
  <div class="main">
    <div class="flex-row">
      <div class="image-box w33">
        <img class="image" src="images/climbing.jpg">
      </div>
      <div class="image-box w33">
        <img class="image" src="images/climbing.jpg">
      </div>
      <div class="image-box w33">
        <img class="image" src="images/climbing.jpg">
      </div>
    </div>


```

// CSS
```
.flex-row {
  display: flex;
}

.w33{
  width: 33.3%;
}

.flex-row .image-box {
  padding:10px;
}

```