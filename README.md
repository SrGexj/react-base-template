# React Base Template 🚀

Template base estructural para proyectos React con **Vite**, **React Router**, **Tailwind CSS**, **Framer Motion**, **Sentry** y **React Query**.

## 📦 Características

- ⚡ **Vite** - Build tool ultrarrápido
- ⚛️ **React 19** - Última versión de React
- 🎨 **Tailwind CSS 4** - Estilos utility-first
- 🎭 **Framer Motion** - Animaciones fluidas
- 🛣️ **React Router DOM** - Navegación SPA
- 🐛 **Sentry** - Monitoreo de errores
- 🔍 **React Query** - Gestión de estado del servidor (opcional)
- 🍪 **Cookie Manager** - Gestión de consentimiento de cookies
- 🌐 **Context API** - Gestión de idiomas y estado global
- ⏳ **Preloader** - Sistema de carga personalizable

> **Nota:** El ApiProvider está incluido pero comentado por defecto. Descoméntalo en `main.jsx` si necesitas usar React Query para llamadas API.

## 🚀 Inicio Rápido

```bash
# 1. Clonar o descargar el template
git clone <tu-repo> mi-proyecto
cd mi-proyecto

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env
# Edita .env con tus valores

# 4. Iniciar desarrollo
npm run dev
```

## 📁 Estructura del Proyecto

```
src/
├── components/          # Componentes reutilizables
│   ├── Header.jsx
│   ├── Footer.jsx
│   └── RouteLoader.jsx
├── context/            # React Contexts
│   ├── apiContext.jsx
│   ├── langContext.jsx
│   └── PreloaderContext.jsx
├── pages/              # Páginas/Vistas
│   ├── Home.jsx
│   └── NotFound.jsx
├── routes/             # Configuración de rutas
│   └── routesConfig.jsx
├── App.jsx             # Componente principal
├── main.jsx            # Punto de entrada
├── App.css             # Estilos globales del App
└── index.css           # Estilos base
```

## 🔧 Configuración

### Variables de Entorno

Edita `.env` con tus configuraciones:

```bash
# Sentry (opcional)
VITE_SENTRY_DSN=tu-sentry-dsn

# API
VITE_API_URL=https://tu-api.com
VITE_API_TOKEN=tu-token

# Cookie Manager
VITE_COOKIE_KIT_ID=tu-cookie-kit-id
```

### Añadir Nuevas Rutas

Edita `src/routes/routesConfig.jsx`:

```javascript
import { Home } from '../pages/Home'
import { About } from '../pages/About'

export const routes = {
  home: {
    path: '/',
    element: <Home />,
    isIndex: true
  },
  about: {
    path: '/about',
    element: <About />,
  },
}
```

### Usar React Query (Opcional)

Si necesitas hacer llamadas a una API, primero descomenta el `ApiProvider` en `src/main.jsx`:

```javascript
// main.jsx
import { ApiProvider } from './context/apiContext.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <ApiProvider>  {/* Descomentar esta línea */}
      <LangProvider>
        {/* ... resto del código */}
      </LangProvider>
    </ApiProvider>  {/* Descomentar esta línea */}
  </StrictMode>
);
```

Luego puedes usarlo en tus componentes:

```javascript
import { useApiQuery } from './context/apiContext'

function MyComponent() {
  const { data, isLoading, error } = useApiQuery('users')

  if (isLoading) return <div>Cargando...</div>
  if (error) return <div>Error: {error.message}</div>

  return <div>{JSON.stringify(data)}</div>
}
```

### Cambiar Idioma

```javascript
import { useLang } from './context/langContext'

function LanguageSelector() {
  const { language, setLang, toggleLanguage } = useLang()

  return (
    <button onClick={toggleLanguage}>
      Idioma: {language === 'es' ? 'Español' : 'English'}
    </button>
  )
}
```

### Usar Preloader

```javascript
import { usePreloader } from './context/PreloaderContext'

function MyComponent() {
  const { showPreloader, hidePreloader } = usePreloader()

  const handleLoad = async () => {
    showPreloader()
    await fetchData()
    hidePreloader()
  }

  return <button onClick={handleLoad}>Cargar datos</button>
}
```

## 📜 Scripts Disponibles

```bash
npm run dev        # Iniciar servidor de desarrollo
npm run build      # Construir para producción
npm run preview    # Previsualizar build de producción
npm run lint       # Ejecutar ESLint
```

## 🎨 Personalización

### Cambiar Colores de Tailwind

Edita `src/index.css` o crea un `tailwind.config.js` si necesitas más control.

### Modificar Loader

Edita `src/components/RouteLoader.jsx` para personalizar el loader.

### Cambiar Header/Footer

Edita `src/components/Header.jsx` y `src/components/Footer.jsx`.

## 📝 Notas

- El template viene con configuración mínima para que puedas personalizarlo fácilmente
- Sentry está configurado para activarse solo en producción
- React Query está configurado con caché de 5 minutos por defecto
- El Cookie Manager requiere un Cookie Kit ID (obtenerlo en tu plataforma de cookies)

## 🤝 Contribuir

Si encuentras mejoras o bugs, siéntete libre de contribuir.

## 📄 Licencia

MIT
