<!DOCTYPE html>
<html>
<head>
  <title>Kickvurse Sneakers</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    body{
      margin:0;
      font-family:Arial;
      background:#111;
      color:white;
    }

    header{
      background:black;
      padding:20px;
      text-align:center;
      border-bottom:2px solid red;
    }

    header h1{
      color:red;
      margin:0;
    }

    .products{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:20px;
      padding:20px;
    }

    .card{
      background:#1e1e1e;
      border-radius:15px;
      overflow:hidden;
      box-shadow:0 0 10px rgba(0,0,0,0.5);
    }

    .card img{
      width:100%;
      height:250px;
      object-fit:cover;
    }

    .card h2{
      padding:10px;
      margin:0;
    }

    .price{
      color:#00ff99;
      padding:0 10px;
      font-size:20px;
    }

    .btns{
      display:flex;
      gap:10px;
      padding:10px;
    }

    .btn{
      flex:1;
      text-align:center;
      padding:12px;
      border:none;
      border-radius:10px;
      text-decoration:none;
      color:white;
      font-weight:bold;
    }

    .order{
      background:red;
    }

    .whatsapp{
      background:green;
    }

    footer{
      text-align:center;
      padding:20px;
      background:black;
      margin-top:20px;
    }
  </style>
</head>

<body>

<header>
  <h1>KICKVURSE 👟</h1>
  <p>Premium Sneaker Store</p>
</header>

<section class="products">

  <div class="card">
    <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1200&auto=format&fit=crop">

    <h2>Nike Air Max</h2>
    <p class="price">$120</p>

    <div class="btns">
      <a class="btn order"
      href="https://wa.me/8801234567890?text=I want to order Nike Air Max">
      Order
      </a>

      <a class="btn whatsapp"
      href="https://wa.me/8801234567890">
      WhatsApp
      </a>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1600185365483-26d7a4cc7519?q=80&w=1200&auto=format&fit=crop">

    <h2>Jordan Retro</h2>
    <p class="price">$180</p>

    <div class="btns">
      <a class="btn order"
      href="https://wa.me/8801234567890?text=I want to order Jordan Retro">
      Order
      </a>

      <a class="btn whatsapp"
      href="https://wa.me/8801234567890">
      WhatsApp
      </a>
    </div>
  </div>

</section>

<footer>
  <h3>Cash On Delivery Available 🚚</h3>
  <p>Contact us on WhatsApp for orders</p>
</footer>

</body>
</html>
