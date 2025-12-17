# jubilant-fiesta
İYİKİ VARSINNN GÜZELİMMM 
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Ada için</title>

<style>
body{
    margin:0;
    height:100vh;
    background:linear-gradient(135deg,#1f1c2c,#928dab);
    display:flex;
    justify-content:center;
    align-items:center;
    font-family: 'Segoe UI', sans-serif;
    color:#fff;
    overflow:hidden;
}

.card{
    background:rgba(255,255,255,0.08);
    padding:50px;
    border-radius:20px;
    text-align:center;
    backdrop-filter: blur(10px);
    animation: fadeIn 2s ease;
    max-width:500px;
}

h1{
    font-size:36px;
    margin-bottom:20px;
    animation: slideDown 1.8s ease;
}

p{
    font-size:18px;
    line-height:1.7;
    opacity:0;
    animation: fadeText 2s ease forwards;
    animation-delay:1.5s;
}

button{
    margin-top:30px;
    padding:14px 28px;
    font-size:16px;
    border:none;
    border-radius:30px;
    background:#fff;
    color:#1f1c2c;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    transform:scale(1.05);
}

.message{
    margin-top:25px;
    font-size:19px;
    display:none;
    animation: fadeIn 1.5s ease;
}

/* Animations */
@keyframes fadeIn{
    from{opacity:0;}
    to{opacity:1;}
}

@keyframes slideDown{
    from{transform:translateY(-30px); opacity:0;}
    to{transform:translateY(0); opacity:1;}
}

@keyframes fadeText{
    to{opacity:1;}
}
</style>
</head>

<body>

<div class="card">
    <h1>Bugün biraz durduk…</h1>
    <p>
        Çünkü bugün sıradan bir gün değil.<br>
        Bugün, varlığıyla iz bırakan birinin günü.
    </p>

    <button onclick="showMessage()">Devam et</button>

    <div class="message" id="msg">
        İyi ki doğdun <b>Ada</b> 🤍<br>
        Kendin gibi kaldığın,<br>
        hayatın seni yormadığı<br>
        nice güzel yıllara.
    </div>
</div>

<script>
function showMessage(){
    document.getElementById("msg").style.display="block";
}
</script>

</body>
</html>
