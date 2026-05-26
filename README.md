# cv-portafolio-pablo

Portafolio profesional responsive de Pablo Albino Casio.

## Ejecutar normal
Abre `index.html` o usa Live Server.

## Docker
```bash
docker build -t cv-portafolio-pablo .
docker run -d -p 8080:80 --name cv-portafolio-pablo cv-portafolio-pablo
```
Abrir: http://localhost:8080

Detener:
```bash
docker stop cv-portafolio-pablo
docker rm cv-portafolio-pablo
```

## Subir a GitHub
```bash
git init
git add .
git commit -m "Portafolio CV Pablo"
git branch -M main
git remote add origin https://github.com/pablocasio/cv-portafolio-pablo.git
git push -u origin main
```

## Publicar con GitHub Pages
Repositorio > Settings > Pages > Branch: main > /root > Save.
