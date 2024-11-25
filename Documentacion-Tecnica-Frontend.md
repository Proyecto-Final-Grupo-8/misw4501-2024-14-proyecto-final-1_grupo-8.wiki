<html>
<body>
<!--StartFragment--><html><head></head><body><p>Gracias por la información actualizada. Aquí tienes la mejora en la <strong>estructura de carpetas</strong>, la descripción de las <strong>rutas</strong> y la mención de la implementación de <strong>internacionalización</strong> para complementar la documentación técnica.</p>
<hr>
<h1><strong>Documentación Técnica del Frontend</strong></h1>
<h2><strong>1. Introducción</strong></h2>
<ul>
<li><strong>Propósito:</strong> Este proyecto es una aplicación para la gestión de issues con funcionalidades de seguimiento, comentarios, autenticación y visualización de tableros de control.</li>
<li><strong>Tecnologías clave:</strong>
<ul>
<li>Framework: <strong>React</strong></li>
<li>Sistema de estilos: <strong>CoreUI</strong></li>
<li>Manejo de gráficos: <strong>React Chart.js</strong></li>
<li>Internacionalización: <strong>React i18next</strong></li>
</ul>
</li>
</ul>
<hr>
<h2><strong>2. Estructura de Carpetas</strong></h2>
<p>La estructura del proyecto está organizada para mantener una separación clara de responsabilidades:</p>
<pre><code class="language-plaintext">.
├── App.js                     # Punto de entrada principal
├── _nav.js                    # Configuración de navegación
├── assets/                    # Recursos estáticos como imágenes y logos
│   ├── brand/                 # Recursos relacionados con la marca
│   │   ├── logo.js
│   │   └── sygnet.js
│   └── images/                # Imágenes utilizadas en la app
│       ├── avatars/
│       ├── logos/
│       ├── react.jpg
│       └── vue.jpg
├── components/                # Componentes reutilizables
│   ├── header/                # Encabezado de la aplicación
│   ├── AppBreadcrumb.js       # Navegación tipo breadcrumb
│   ├── AppSidebar.js          # Barra lateral
│   └── ProtectedRoute.js      # Protección de rutas
├── i18n.js                    # Configuración de internacionalización
├── index.js                   # Punto de entrada de React
├── layout/                    # Componentes de layout principales
│   └── DefaultLayout.js       # Estructura base para la aplicación
├── local/                     # Traducciones para internacionalización
│   ├── en/
│   │   └── translation.json
│   └── es/
│       └── translation.json
├── routes.js                  # Definición de rutas
├── scss/                      # Estilos personalizados
│   ├── _custom.scss
│   ├── _theme.scss
│   └── _variables.scss
├── store.js                   # Configuración de estados globales (si aplica)
└── views/                     # Vistas principales
    ├── base/                  # Componentes básicos (tabs, tablas, etc.)
    ├── buttons/               # Componentes relacionados con botones
    ├── charts/                # Componentes de gráficos
    ├── dashboard/             # Vista principal del dashboard
    ├── forms/                 # Componentes para formularios
    ├── icons/                 # Iconos personalizados
    ├── notifications/         # Notificaciones, modales y toasts
    ├── pages/                 # Vistas principales de la app
    │   ├── DashboardAccess/   # Tableros de control
    │   ├── issueDetail/       # Detalles de un issue
    │   ├── login/             # Página de inicio de sesión
    │   ├── register/          # Registro de usuarios
    │   └── page404/           # Página de error 404
    ├── theme/                 # Personalización de temas
    └── widgets/               # Widgets reutilizables
</code></pre>
<hr>
<h2><strong>3. Configuración de Rutas</strong></h2>
<p>Las rutas están definidas en <code inline="">routes.js</code> y permiten una navegación dinámica dentro de la aplicación:</p>
<h3><strong>Rutas principales:</strong></h3>

Ruta | Nombre | Componente asociado
-- | -- | --
/login | Login | Login
/register | Register | Register
/dashboard | Dashboard | Dashboard
/issues/:id | Issue Detail | IssueDetail
/control | Dashboards | DashboardAccess
/theme/colors | Colors | Colors
/theme/typography | Typography | Typography


<h3><strong>Componentes dinámicos cargados con <code inline="">React.lazy</code>:</strong></h3>
<p>Las vistas más grandes y que no se cargan inicialmente utilizan <code inline="">React.lazy</code> para mejorar el rendimiento. Ejemplo:</p>
<pre><code class="language-javascript">const Dashboard = React.lazy(() =&gt; import('./views/dashboard/Dashboard'));
const IssueDetail = React.lazy(() =&gt; import('./views/pages/issueDetail/IssueDetail'));
</code></pre>
<hr>
<h2><strong>4. Internacionalización</strong></h2>
<ul>
<li><strong>Biblioteca utilizada:</strong> <code inline="">react-i18next</code>.</li>
<li><strong>Archivos de traducción:</strong>
<ul>
<li><code inline="">local/en/translation.json</code> para inglés.</li>
<li><code inline="">local/es/translation.json</code> para español.</li>
</ul>
</li>
<li><strong>Uso en componentes:</strong>
<pre><code class="language-javascript">import { useTranslation } from 'react-i18next';

const { t } = useTranslation();

&lt;h1&gt;{t('Welcome to the Dashboard')}&lt;/h1&gt;;
</code></pre>
</li>
<li><strong>Configuración inicial:</strong> <code inline="">i18n.js</code> establece los idiomas predeterminados.</li>
</ul>
---

## **5. Instalación y Configuración**
   1. **Instalación del proyecto:**
      ```bash
      git clone <repo-url>
      cd <project-directory>
      npm install
      npm run dev
      ```
   2. **Requisitos:** Node.js v16 o superior.
   3. **Entorno de desarrollo:** Vite.

---

## **6. Despliegue**
   - **Integración continua:** Configurado con GitHub Actions. Despliegue automático si el commit incluye "deploy".
   - **Producción:** 
     - Endpoint de la API: `https://backend-781163639586.us-central1.run.app/api/`.

---

## **7. Pruebas**
   - **Pruebas unitarias:** Implementadas con Jest para componentes críticos.

---

## **8. Ejemplo de Gráfico: Tableros de Control**
   - **Código:**
     ```javascript
     <CChartPie
       data={{
         labels: ['Open', 'Closed', 'Pending'],
         datasets: [
           {
             data: [10, 20, 5],
             backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56'],
           },
         ],
       }}
     />
     ```
</body>
</html>