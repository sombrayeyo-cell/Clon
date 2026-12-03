# Clon
Que se pueda tener dos cuentas distintas en un solo te teléfono y para ingresar a cada una se tendrá que poner una contraseña distinta en el patrón de inicio
echo "# Clon" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sombrayeyo-cell/Clon.git
git push -u origin main
