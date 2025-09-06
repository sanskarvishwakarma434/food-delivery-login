# food-delivery-login
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Food Delivery Login</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f7f3e9;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    #login-box {
      background-color: #fff;
      padding: 20px 30px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      width: 300px;
      text-align: center;
    }

    #login-box h2 {
      margin-bottom: 20px;
      color: #ff6600;
    }

    #login-box input[type="text"],
    #login-box input[type="password"] {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ddd;
      border-radius: 4px;
      font-size: 16px;
    }

   
    #login-box input[type="submit"] {
      background-color: #ff6600;
      color: white;
      border: none;
      padding: 10px;
      width: 100%;
      border-radius: 4px;
      font-size: 18px;
      cursor: pointer;
    }

    #login-box input[type="submit"]:hover {
      background-color: #e65c00;
    }
  </style>
</head>
<body>
  <div id="login-box">
    <h2>Food Delivery Login</h2>
    <form>
      <input type="text" id="username" placeholder="Username" required />
      <input type="password" id="password" placeholder="Password" required />
      <input type="submit" value="Login" />
    </form>
  </div>
</body>
</html>
