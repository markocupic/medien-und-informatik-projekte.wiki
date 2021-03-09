# Webseite - Header mit Hintergrundbild und Text

```
<!DOCTYPE html>
<html lang="en" dir="ltr">

<head>
  <meta charset="utf-8">
  <title>meine tolle Webseite</title>
  <link rel="stylesheet" href="styles/style.css">
</head>

<body>
  <div class="header">
    <div class="textbox-header">
      <h1>Welcome to my site</h1>
    </div>
  </div>

  <div class="main">
      <!-- -->
  </div>
  <div class="footer">
      <!-- -->
  </div>

</body>

</html>

```

```
/** style.css
.header {
  height: 400px;
  /** Pfad zum Bild immer aus der Sicht des Stylesheets **/
  background-image: url("../images/header.jpg");
  background-size: cover;
  display: flex;
  align-items: center;
  justify-content: center;
}

.header .textbox-header{
  background-color: #ffffff85;
}

.header .textbox-header h1{
  margin: 1rem;
  font-size: 2rem;
}
```
