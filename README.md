<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para ti ❤️</title>
<style>
body{
    margin:0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg,#ff9a9e,#fad0c4);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
    color:white;
}

.container{
    background: rgba(0,0,0,0.3);
    padding:40px;
    border-radius:20px;
    backdrop-filter: blur(10px);
}

h1{
    font-size:40px;
}

.gallery{
    margin-top:20px;
}

.gallery img{
    width:150px;
    height:150px;
    object-fit:cover;
    border-radius:15px;
    margin:10px;
    box-shadow:0 10px 20px rgba(0,0,0,0.4);
    transition: transform 0.3s;
}

.gallery img:hover{
    transform: scale(1.1);
}

.heart{
    font-size:50px;
    animation: latido 1s infinite;
}

@keyframes latido{
    0%{transform:scale(1)}
    50%{transform:scale(1.2)}
    100%{transform:scale(1)}
}
</style>
</head>

<body>

<div class="container">

<div class="heart">❤️</div>

<h1>Feliz Día de la Mujer</h1>

<p>
Hoy quiero recordarte lo increíble que eres.  
Eres fuerte, hermosa, inteligente y haces mi vida mucho más feliz.  
Gracias por existir y por estar conmigo.  
Te amo muchísimo ❤️
</p>

<div class="gallery">

<img src="foto1.jpg">
<img src="foto2.jpg">
<img src="foto3.jpg">

</div>

</div>

</body>
</html>
