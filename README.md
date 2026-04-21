# Constructor de ATE - Versión HTML Estática

## 📋 Descripción

Este es el **Constructor de ATE (Actividades Tecnológicas Escolares)** compilado a HTML estático. Es una aplicación web completa que permite a docentes diseñar y construir Actividades Tecnológicas Escolares de forma estructurada y pedagógica.

## 🚀 Instalación y Uso

### Opción 1: Servidor Local Simple

1. **Extrae los archivos** del ZIP en una carpeta
2. **Abre una terminal** en esa carpeta
3. **Ejecuta un servidor local** (elige uno):

#### Con Python 3:
```bash
python -m http.server 8000
```

#### Con Python 2:
```bash
python -m SimpleHTTPServer 8000
```

#### Con Node.js (si tienes instalado):
```bash
npx http-server
```

#### Con PHP:
```bash
php -S localhost:8000
```

4. **Abre tu navegador** en: `http://localhost:8000`

### Opción 2: Hosting en la Nube

Puedes subir estos archivos a cualquier servicio de hosting estático:

- **Netlify** - Arrastra y suelta los archivos
- **Vercel** - Importa el repositorio
- **GitHub Pages** - Sube a un repositorio
- **Firebase Hosting** - Usa Firebase CLI
- **AWS S3** - Carga los archivos
- **Cloudflare Pages** - Conecta tu repositorio

### Opción 3: Servidor Web Tradicional

Copia todos los archivos a la carpeta `public_html` de tu servidor web (Apache, Nginx, etc.)

## 📁 Estructura de Archivos

```
.
├── index.html              # Archivo principal (abre este)
├── assets/                 # Archivos compilados
│   ├── index-CO17QnyL.css # Estilos CSS
│   ├── index-BOivyTAx.js  # Código JavaScript principal
│   ├── index.es-BFiVWyEj.js
│   ├── html2canvas.esm-B0tyYwQk.js
│   └── purify.es-dhnUglUx.js
└── __manus__/             # Archivos de utilidad
    ├── debug-collector.js
    └── version.json
```

## ✨ Características

### 6 Fases de Diseño Interactivo

1. **🎯 Situación Problema** - Contextualización y análisis del entorno
2. **⭐ Objetivos** - Definición de competencias y alineación curricular MEN
3. **📚 Contenidos** - Contenidos conceptuales, procedimentales y actitudinales
4. **🎬 Secuencia Didáctica** - Estrategias pedagógicas, momentos y duración
5. **🛠️ Recursos** - Materiales, herramientas, espacios y presupuesto
6. **✅ Evaluación** - Criterios, instrumentos y retroalimentación

### Funcionalidades Principales

- ✅ Wizard paso a paso con navegación lateral
- ✅ Vista previa en tiempo real de los datos
- ✅ Indicadores de progreso por fase y general
- ✅ Validación y checklists pedagógicos
- ✅ **Generación de PDF profesional** descargable
- ✅ Interfaz responsiva (funciona en móvil, tablet y desktop)
- ✅ Diseño pedagógico vibrante y motivador

## 📥 Generación de PDF

Al completar todas las fases, puedes:

1. Hacer clic en el botón **"Descargar PDF"** en la barra lateral
2. Se generará automáticamente un documento PDF profesional
3. El PDF contiene toda la información estructurada de tu ATE
4. Listo para imprimir o compartir

## 🌐 Requisitos

- **Navegador moderno** (Chrome, Firefox, Safari, Edge)
- **Conexión a Internet** (para cargar fuentes de Google)
- **JavaScript habilitado**

## 🔧 Solución de Problemas

### "La página no carga"
- Verifica que el servidor esté corriendo
- Asegúrate de estar en la URL correcta
- Limpia el caché del navegador (Ctrl+Shift+Delete)

### "Los estilos no se ven"
- Verifica que la carpeta `assets/` esté presente
- Comprueba que todos los archivos se extrajeron correctamente

### "El PDF no se descarga"
- Verifica que JavaScript esté habilitado
- Intenta en otro navegador
- Comprueba que no hay bloqueadores de ventanas emergentes

## 📝 Notas Importantes

- La aplicación es **completamente funcional sin conexión a internet** después de cargar
- Los datos se guardan en la memoria del navegador (sesión actual)
- Para persistencia de datos entre sesiones, considera agregar un backend

## 🎓 Basado en

- **Constructivismo de Papert** - Aprendizaje significativo mediante construcción
- **Enfoque MEN** - Alineado con el currículo colombiano
- **Pedagogía STEAM** - Integración de ciencia, tecnología, ingeniería, arte y matemáticas

## 📞 Soporte

Para problemas o sugerencias, contacta al desarrollador.

---

**Versión:** 1.0.0  
**Última actualización:** Abril 2026  
**Licencia:** MIT
