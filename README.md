# 🌸 Notju4na corner 🌸

¡Bienvenido al repositorio de mi blog personal! Este es un rincón web diseñado con una estética nostálgica de los años 2000, optimizado para ser liviano, responsivo y fácil de actualizar.

Puedes ver el sitio en producción aquí: [notju4na.neocities.org](https://notju4na.neocities.org/)

---

## 🖥️ Características del Código

Este es mi primer proyecto usando html y css. Cuenta con manejo de titulos, divisiones, manejo de style, y funciones con javascript


<!DOCTYPE html>
<html>
  <head>
    <title>i'mnotju4nahere</title>
    <style> 
    body {
  background: linear-gradient(#e9bcca, #ffe9f0);
  min-height: 100vh;
}
    body {
  max-width: 600px;
  margin: 0 auto;
}
body { font-family: "Courier New"
      }
 h1{
        color:#db3167;
        text-align: center;
      }
      h3{ 
        color: #d81c58}
         a {
        color: mediumvioletred;
      }
      a:visited { color: #5314cd; }
      .intro {
        background-color: white;
          color: black;
          border: 2px dashed pink;
          border-radius: 12px;
          padding: 15px;
          text-align: center;
          
      }
      .movies {
         background-image: url("Disco.jpeg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
          color: black;
          border: 2px dashed pink;
          border-radius: 12px;
          padding: 15px;
          
      }
      .currently {
        background-color: #f8d7e7;
        color: #d025a7;
        border: 2px groove pink;
        border-radius: 12px;
          padding: 15px;
          }
      .monthly {
         background-image: url("Pink aura.jpeg");
         background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
        background-attachment: fixed;
        color: #212121;
        border: 2px groove pink;
        border-radius: 12px;
          padding: 15px;
          }
      /* Contenedor principal que mantiene la proporción */
.pearpad-container {
  position: relative;
  max-width: 600px; /* Puedes ajustar el tamaño máximo que quieras en tu web */
  margin: 30px auto;
  display: block;
}

/* Hace que la imagen ocupe el 100% del contenedor */
.pearpad-bg {
  width: 100%;
  height: auto;
  display: block;
}

/* Caja invisible exactamente sobre la pantalla blanca y azul */
.pearpad-screen {
  position: absolute;
  /* Coordenadas en % calculadas para encajar en el recuadro del PearPad */
  top: 21%;
  left: 30.6%;
  width: 50.8%;
  height: 50%;
  
  /* Distribución del contenido dentro de la pantalla */
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-sizing: border-box;
  padding: 10px;
}

/* El texto de tu pensamiento */
.theslap-status {
  font-family: 'Arial', sans-serif;
  font-size: clamp(0.7rem, 2.5vw, 1.1rem); /* Escala el texto según el tamaño de la pantalla */
  color: #333333;
  line-height: 1.3;
  text-align: left;
  overflow-y: auto; /* Si el texto es muy largo, saldrá una barra de scroll interna */
  height: 75%;
}

/* El contenedor del feeling (coincide con la franja azul de abajo) */
.theslap-feeling {
  display: flex;
  align-items: center;
  gap: 5px;
  height: 20%;
  font-family: 'Arial Black', Impact, sans-serif;
  font-size: clamp(0.6rem, 2vw, 0.95rem);
}

/* La palabra "FEELING:" roja del diseño */
.feeling-label {
  color: #bf1531; /* Rojo característico de TheSlap */
  letter-spacing: 0.5px;
}

/* El estado de ánimo que tú elijas */
.feeling-value {
  color: #1b75bc; /* Azul de la barra inferior */
}
        

        
    </style>
  </head>
  <body>
  <h1>Notju4na corner <3 <img src="Valentina.gif" height="100" width="60" frameborder="0" scrolling="no" alt="Valentina"></h1>
    <h3> Welcome to my mini land!</h3>
    <div class= intro>
    <blockquote>
    <h2> <strong> A bit about me... <img = src = "Pink Laptop.png" height="50" width="30" frameborder="0" scrolling="no" alt="Valentina"> </strong> </h2>
    <p> I'm just a born in the earlies 2000's girl that like learning programming and love moda + cute stuff. A pinterest rat &hearts; </p>
    </blockquote>
    </div>
    
    <div class = movies>
    <blockquote>
    <details> <summary> <strong>Favorite movies</strong>
   </summary>
    <ul>
      <li> <img src = "ten.jpeg"  height="100" width="60" frameborder="0" scrolling="no" alt="Ten thing I hate about you">ten things i hate about you </li>
      <li> <img src = "mammamia.jpeg" height="100" width="60" frameborder="0" scrolling="no" alt="Mamma mia"> mamma mia </li>
      <li><img src = "La.jpeg" height="100" width="60" frameborder="0" scrolling="no" alt="Lala land"> lala land</li>
    </ul>
    </details>
    </blockquote>
    </div>
    
    <div class=currently>
    <blockquote>
    <details> <summary> <strong> Currently</strong>
    </summary>
    <ul>
      <li> <img src = "vinilo.png"  height="30" width="30" frameborder="0" scrolling="no" alt="Vinile refes to music">: <em> you seem pretty sad for a girl so in love</em> By Olivia Rodrigo</li>
      <li> <img src = "TV.png" height="30" width="30" frameborder="0" scrolling="no" alt="TV refes to series or movies">: One tree hill <em>(s:2)</em></li>
      <li> <img src= "Libro.png" height="30" width="30" frameborder="0" scrolling="no" alt="Book">: <em> "Futbol y matematica, los datos no se manchan"</em> By Willy Durán y Waldermar Igleseias</li>
    </ul>
    </details>
    </blockquote>
    </div>
    <div class= monthly>
    <strong> Favs of the month <span id="today"></span>/12 </strong> <img src= "diario.png" height="50" width="50" frameborder="0" scrolling="no" alt="Newspaper">
    <a><small> Here I just drop off all my highligths of the monnth </small></a>
    <ul>
      <li> One tree hill, I just started it and it become an obssesion already</li>
      <li> Red lips, I won't say how influeced by liv i was on this one</li>
      <li> One last time by Ariana, i was fan of this song in 2016 but i lost it for year, my bf found it for me the other day and i'm loving ittt. Also i'm listening more from her and she's stunning</li>
      <li> Neocities, I just got here and I already love it &hearts; </li>
    </ul>
    </div>
    <div class="pearpad-container">
  <img src="Victorius.png" alt="TheSlap PearPad" class="pearpad-bg">

  <div class="pearpad-screen">
    
    <div class="theslap-status">
      <p>I'm so happy of how this web looks!!</p>
    </div>
    
    <div class="theslap-feeling">
      <span class="feeling-label">FEELING:</span>
      <span class="feeling-value">Creative </span>
    </div>

  </div>
</div>
    <p>My socials: <a
    href="https://x.com/notju4na"> Twitter</a>. <a href= "https://ar.pinterest.com/juanavalentinoo/"> Pinterest</a>.</p>
    
    <img src="/neocities.png" alt="The Neocities cat">
    <a style="position:fixed;z-index:1339; !important;top:55px;right:3px;" href="http://www.snazzyspace.com/generators/viewer-counter/" title="SnazzySpace.com Viewer Counter" target="_blank"><img src="http://www.snazzyspace.com/generators/viewer-counter/counter.php/fid=1784080660/style=0/counter.png" border="0"></a> 
    <p> -By Juana &hearts;</p>
    
    <script> 

var today = new Date()
      document.getElementById('today').textContent = today.getMonth()
      var date = new Date()
      document.getElementById('date').textcontect = date.getToday()
    </script>
  </body>
</html>
