# Guía de Despliegue - Constructor de ATE

## 🌐 Opciones de Despliegue

Este documento te guía a través de diferentes formas de desplegar tu Constructor de ATE en internet.

---

## 1. 🚀 NETLIFY (Recomendado - Más Fácil)

### Método A: Drag & Drop (Sin código)

1. Ve a [netlify.com](https://netlify.com)
2. Crea una cuenta gratuita
3. En el dashboard, busca **"Drag & drop your site"**
4. Arrastra y suelta la carpeta `ate-builder-export`
5. ¡Listo! Tu sitio está en vivo en una URL como `https://xxx.netlify.app`

### Método B: Con GitHub (Más profesional)

1. Sube los archivos a un repositorio GitHub
2. Ve a [netlify.com](https://netlify.com) y conecta tu GitHub
3. Selecciona el repositorio
4. Netlify desplegará automáticamente
5. Cada vez que hagas push, se actualiza automáticamente

---

## 2. 📦 VERCEL

1. Ve a [vercel.com](https://vercel.com)
2. Crea una cuenta gratuita
3. Haz clic en **"New Project"**
4. Importa tu repositorio de GitHub o sube los archivos
5. Vercel detectará automáticamente que es un proyecto estático
6. ¡Listo! Tu sitio está en vivo

---

## 3. 🐙 GITHUB PAGES (Gratis)

### Paso a Paso:

1. **Crea un repositorio en GitHub**
   - Nombre: `ate-constructor` (o el que prefieras)
   - Hazlo público

2. **Sube los archivos**
   ```bash
   git clone https://github.com/tuusuario/ate-constructor.git
   cd ate-constructor
   # Copia aquí los archivos del Constructor
   git add .
   git commit -m "Initial commit"
   git push
   ```

3. **Activa GitHub Pages**
   - Ve a Settings > Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Save

4. **Tu sitio estará en:**
   - `https://tuusuario.github.io/ate-constructor`

---

## 4. ☁️ FIREBASE HOSTING

### Instalación:

```bash
# 1. Instala Firebase CLI
npm install -g firebase-tools

# 2. Inicia sesión
firebase login

# 3. Inicializa Firebase
firebase init hosting

# 4. Cuando pregunte por la carpeta pública, escribe: .
# 5. Cuando pregunte si es SPA, responde: No

# 6. Copia los archivos del Constructor aquí

# 7. Despliega
firebase deploy
```

Tu sitio estará en: `https://tuproyecto.firebaseapp.com`

---

## 5. 🌍 AWS S3 + CloudFront

### Paso a Paso:

1. **Crea un bucket S3**
   - Ve a AWS S3 Console
   - Crea un nuevo bucket
   - Desactiva "Block all public access"

2. **Sube los archivos**
   - Sube todos los archivos del Constructor
   - Asegúrate de que `index.html` esté en la raíz

3. **Configura para sitio estático**
   - Properties > Static website hosting
   - Index document: `index.html`
   - Error document: `index.html`

4. **Configura CloudFront (CDN)**
   - Crea una distribución CloudFront
   - Origin: Tu bucket S3
   - Default root object: `index.html`

Tu sitio estará disponible a través de CloudFront

---

## 6. 🐳 DOCKER + HEROKU

### Dockerfile:

```dockerfile
FROM node:18-alpine
WORKDIR /app
RUN npm install -g http-server
COPY . .
EXPOSE 8080
CMD ["http-server", "-p", "8080", "-g"]
```

### Deploy a Heroku:

```bash
# 1. Instala Heroku CLI
# 2. Inicia sesión
heroku login

# 3. Crea una app
heroku create tu-app-name

# 4. Despliega
git push heroku main
```

Tu sitio estará en: `https://tu-app-name.herokuapp.com`

---

## 7. 🏠 SERVIDOR PROPIO (VPS)

### Con Nginx:

```bash
# 1. SSH a tu servidor
ssh user@tuservidor.com

# 2. Instala Nginx
sudo apt-get install nginx

# 3. Copia los archivos
scp -r ate-builder-export/* user@tuservidor.com:/var/www/html/

# 4. Reinicia Nginx
sudo systemctl restart nginx
```

Tu sitio estará en: `http://tuservidor.com`

### Con Apache:

```bash
# 1. SSH a tu servidor
ssh user@tuservidor.com

# 2. Copia los archivos a public_html
scp -r ate-builder-export/* user@tuservidor.com:~/public_html/

# 3. Asegúrate de que .htaccess esté configurado para SPA
```

---

## 8. 🔧 CONFIGURACIÓN DE DOMINIO PERSONALIZADO

### Para cualquier plataforma:

1. **Compra un dominio** en:
   - Namecheap
   - GoDaddy
   - Google Domains
   - Etc.

2. **Configura los DNS** según tu plataforma:

#### Netlify:
- Ve a Domain settings
- Agrega tu dominio personalizado
- Sigue las instrucciones de DNS

#### Vercel:
- Ve a Settings > Domains
- Agrega tu dominio
- Configura los registros DNS

#### GitHub Pages:
- Ve a Settings > Pages
- Agrega tu dominio personalizado
- Configura los registros DNS

---

## 📋 COMPARATIVA DE PLATAFORMAS

| Plataforma | Precio | Facilidad | Escalabilidad | Recomendado |
|-----------|--------|-----------|---------------|------------|
| Netlify | Gratis | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ SÍ |
| Vercel | Gratis | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ SÍ |
| GitHub Pages | Gratis | ⭐⭐⭐⭐ | ⭐⭐⭐ | ✅ SÍ |
| Firebase | Gratis | ⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ SÍ |
| AWS S3 | Bajo costo | ⭐⭐ | ⭐⭐⭐⭐⭐ | Para grandes proyectos |
| Heroku | Pago | ⭐⭐⭐ | ⭐⭐⭐⭐ | Para backends |
| VPS Propio | Variable | ⭐⭐ | ⭐⭐⭐⭐⭐ | Para control total |

---

## ✅ CHECKLIST PRE-DESPLIEGUE

Antes de desplegar, verifica:

- [ ] Todos los archivos están incluidos
- [ ] El archivo `index.html` está en la raíz
- [ ] La carpeta `assets/` contiene todos los archivos CSS y JS
- [ ] Probaste localmente con `python -m http.server`
- [ ] El PDF se descarga correctamente
- [ ] Los formularios funcionan correctamente
- [ ] La vista previa se actualiza en tiempo real

---

## 🆘 SOLUCIÓN DE PROBLEMAS

### "Error 404 - Página no encontrada"
**Solución:** Asegúrate de que `index.html` está en la raíz y que la carpeta `assets/` existe

### "Los estilos no se cargan"
**Solución:** Verifica que todos los archivos en `assets/` se subieron correctamente

### "El PDF no se descarga"
**Solución:** Verifica que `jspdf` está incluido en los archivos JavaScript

### "La aplicación es lenta"
**Solución:** Considera usar un CDN como Cloudflare para cachear estáticamente

---

## 🎯 PRÓXIMOS PASOS

Después de desplegar:

1. **Prueba en diferentes navegadores**
2. **Prueba en móvil**
3. **Comparte el enlace con docentes**
4. **Recopila feedback**
5. **Considera agregar un backend** para guardar datos

---

## 📞 SOPORTE

Para problemas específicos de despliegue, consulta la documentación oficial de cada plataforma.

---

**Última actualización:** Abril 2026
