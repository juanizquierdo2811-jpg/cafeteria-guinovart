<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cafetería El Guinovart</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: #fafafa;
}

/* HEADER */
header {
  background: url('https://images.unsplash.com/photo-1550547660-d9450f859349') center/cover;
  color: white;
  text-align: center;
  padding: 90px 20px;
}
header h1 {
  font-size: 3em;
  margin: 0;
}
header p {
  font-size: 1.2em;
}

/* MENU */
.menu {
  padding: 30px;
  max-width: 900px;
  margin: auto;
}
.menu h2 {
  text-align: center;
  margin-bottom: 25px;
}

.item {
  background: white;
  border-radius: 15px;
  margin: 15px 0;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.item h3 {
  margin: 0;
}
.item p {
  margin: 5px 0 0;
  color: #666;
}
.precio {
  font-weight: bold;
  color: #e67e22;
  font-size: 1.2em;
}

/* WHATSAPP */
.whatsapp {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25D366;
  color: white;
  padding: 15px 20px;
  border-radius: 50px;
  text-decoration: none;
  font-weight: bold;
  box-shadow: 0 4px 10px rgba(0,0,0,0.3);
}

/* FOOTER */
footer {
  background: #222;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 40px;
}
</style>
</head>

<body>

<header>
  <h1>☕ Cafetería El Guinovart</h1>
  <p>Bocadillos y desayunos en Algemesí</p>
</header>

<div class="menu">
  <h2>Nuestros Bocadillos</h2>

  <div class="item">
    <div>
      <h3>Guinovart Clásico</h3>
      <p>Jamón serrano, tomate y aceite de oliva</p>
    </div>
    <div class="precio">4,50€</div>
  </div>

  <div class="item">
    <div>
      <h3>Especial de la Casa</h3>
      <p>Lomo, queso fundido, huevo y salsa especial</p>
    </div>
    <div class="precio">5,50€</div>
  </div>

  <div class="item">
    <div>
      <h3>Vegetal Fresco</h3>
      <p>Atún, lechuga, tomate y huevo cocido</p>
    </div>
    <div class="precio">4,80€</div>
  </div>

  <div class="item">
    <div>
      <h3>Pollo Crujiente</h3>
      <p>Pollo rebozado, queso cheddar y mayonesa</p>
    </div>
    <div class="precio">5,90€</div>
  </div>

</div>

<a class="whatsapp" href="https://wa.me/34600123456" target="_blank">
  📲 Pedir por WhatsApp
</a>

<footer>
  <p>📍 Algemesí (Valencia)</p>
  <p>📞 600 123 456</p>
  <p>🕒 Abierto de 7:30 a 21:00</p>
</footer>

</body>
</html>
