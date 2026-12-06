
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>$4.99 Waste of Money</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: #858585;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial, sans-serif;
  text-align: center;
}

.container {
  padding: 25px;
  max-width: 500px;
}

.message {
  color: #555555;
  font-size: 30px;
  font-weight: bold;
  line-height: 1.5;
}

.price {
  color: #ffffff;
}

.insult {
  color: #d3d3d3;
  font-size: 23px;
  font-weight: normal;
  margin-top: 15px;
}

button {
  margin-top: 55px;
  padding: 17px 25px;
  background: #666666;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
}

button:active {
  transform: scale(0.97);
}
</style>
</head>

<body>

<div class="container">

  <div class="message">
    You paid <span class="price">$4.99</span>
    for this app.
  </div>

  <div class="insult">
    I hope you're proud of yourself.
  </div>

  <button onclick="alert('Imagine spending another $4.99.')">
    Waste another $4.99
  </button>

</div>

</body>
</html>
