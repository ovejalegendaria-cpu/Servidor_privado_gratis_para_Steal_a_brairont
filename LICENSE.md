# crea una carpeta para trabajar y entra
mkdir sitio-steal && cd sitio-steal

# crea index.html (usa la contraseña que quieras; aquí uso gamer123)
cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="robots" content="noindex, nofollow" />
  <title>Unirse al server privado de Steal a Brairont</title>
  <style>body{background:#111;color:#fff;font-family:Arial;text-align:center;padding:50px}h1{color:#ff4747}.btn{display:inline-block;margin-top:20px;padding:12px 22px;background:#ff4747;color:#fff;text-decoration:none;font-size:18px;border-radius:10px;border:none;cursor:pointer}.btn:hover{background:#d93434}input{padding:8px;border-radius:6px;border:none;margin-right:8px}.small{font-size:14px;color:#bbb;margin-top:10px}</style>
</head>
<body>
  <h1>🔑 Únete a mi server privado de Steal a Brairont 🔑</h1>
  <p>Introduce la contraseña para ver el enlace al servidor:</p>
  <div id="gate">
    <input id="pw" placeholder="Contraseña" />
    <button class="btn" onclick="check()">Entrar</button>
  </div>
  <div id="link" style="display:none;margin-top:18px;">
    <a id="serverLink" class="btn" href="#" target="_blank" rel="noopener noreferrer">Entrar al Servidor 🚪</a>
    <p class="small">La URL se abrirá en una nueva pestaña.</p>
  </div>
  <script>
    const PASSWORD = 'gamer123'; // <-- cámbiala si quieres
    const SERVER_URL = 'https://www.roblox.com/share?code=a74ac4629a45864c891e5f12decf9583&type=Server';
    function check(){
      const v = document.getElementById('pw').value;
      if (v === PASSWORD){
        document.getElementById('gate').style.display = 'none';
        const a = document.getElementById('serverLink');
        a.href = SERVER_URL;
        document.getElementById('link').style.display = 'block';
      } else alert('Contraseña incorrecta');
    }
  </script>
</body>
</html>
EOF

# crea README
cat > README.md <<'EOF'
# Servidor_privado_gratis_para_Steal_a_brairont

Página para unirse al servidor privado del juego "Steal a Brairont" (Roblox).

Instrucciones:
- Visita la página publicada o abre index.html localmente.
- Introduce la contraseña y haz clic en "Entrar al Servidor".

(Protección simple del lado cliente; no es segura contra quien vea el código fuente.)
EOF

# sube todo al repo remoto que ya creaste
git init
git add .
git commit -m "Primer commit - sitio para servidor privado"
git branch -M main
git remote add origin https://github.com/ovejalegendaria-cpu/Servidor_privado_gratis_para_Steal_a_brairont.git
git push -u origin main
