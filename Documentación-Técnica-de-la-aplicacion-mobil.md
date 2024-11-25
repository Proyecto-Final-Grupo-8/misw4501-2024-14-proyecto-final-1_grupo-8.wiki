<html>

<body>
  <!--StartFragment-->
  <html>

  <head></head>

  <body>
    <h1><strong>Documentación Técnica de la aplicación móvil</strong></h1>
    <hr>
    <h2><strong>1. Introducción</strong></h2>
    <ul>
      <li><strong>Propósito:</strong><br>
        Esta aplicación permite la gestión eficiente de issues mediante funcionalidades de seguimiento, comentarios,
        autenticación y visualización de tableros de control.</li>
      <li><strong>Tecnologías clave:</strong>
        <ul>
          <li><strong>Framework:</strong> React</li>
          <li><strong>Estilos:</strong> CoreUI</li>
          <li><strong>Gráficos:</strong> React Chart.js</li>
          <li><strong>Internacionalización:</strong> React i18next</li>
        </ul>
      </li>
    </ul>
    <hr>
    <h2><strong>2. Estructura de Carpetas</strong></h2>
    <p>La estructura del proyecto está diseñada para mantener una separación clara de responsabilidades, promoviendo la
      escalabilidad y el mantenimiento:</p>
    <pre><code class="language-plaintext">.
├── App.js                     # Punto de entrada principal
├── _nav.js                    # Configuración de navegación
├── assets/                    # Recursos estáticos
│   ├── brand/                 # Elementos relacionados con la marca
│   └── images/                # Imágenes utilizadas en la app
├── components/                # Componentes reutilizables
│   ├── header/                # Encabezado de la aplicación
│   ├── AppBreadcrumb.js       # Breadcrumb para navegación
│   ├── AppSidebar.js          # Barra lateral
│   └── ProtectedRoute.js      # Gestión de rutas protegidas
├── i18n.js                    # Configuración de internacionalización
├── index.js                   # Punto de entrada de React
├── layout/                    # Componentes de layout principales
│   └── DefaultLayout.js       # Estructura base
├── local/                     # Archivos de traducción
│   ├── en/                    # Traducción en inglés
│   └── es/                    # Traducción en español
├── routes.js                  # Definición de rutas
├── scss/                      # Estilos personalizados
│   ├── _custom.scss
│   ├── _theme.scss
│   └── _variables.scss
├── store.js                   # Configuración de estados globales
└── views/                     # Vistas principales
    ├── base/                  # Elementos básicos (tabs, tablas, etc.)
    ├── buttons/               # Botones personalizados
    ├── charts/                # Componentes de gráficos
    ├── dashboard/             # Vista principal del dashboard
    ├── forms/                 # Formularios
    ├── icons/                 # Iconos personalizados
    ├── notifications/         # Notificaciones, modales, toasts
    ├── pages/                 # Vistas clave de la aplicación
    │   ├── DashboardAccess/   # Tableros de control
    │   ├── issueDetail/       # Detalle de issues
    │   ├── login/             # Inicio de sesión
    │   ├── register/          # Registro de usuarios
    │   └── page404/           # Página de error 404
    ├── theme/                 # Personalización del tema
    └── widgets/               # Widgets reutilizables
</code></pre>
    <hr>
    <h2><strong>3. Configuración de Rutas</strong></h2>
    <h3><strong>Rutas principales</strong></h3>

    Ruta | Nombre | Componente asociado
    -- | -- | --
    /login | Login | Login
    /register | Register | Register
    /dashboard | Dashboard | Dashboard
    /issues/:id | Issue Detail | IssueDetail
    /control | Dashboards | DashboardAccess
    /theme/colors | Colors | Colors
    /theme/typography | Typography | Typography


    <h3><strong>Carga dinámica con <code inline="">React.lazy</code></strong></h3>
    <p>Se utiliza <code inline="">React.lazy</code> para optimizar el rendimiento al cargar componentes grandes de forma
      dinámica.<br>
      Ejemplo:</p>
    <pre><code class="language-javascript">const Dashboard = React.lazy(() =&gt; import('./views/dashboard/Dashboard'));
const IssueDetail = React.lazy(() =&gt; import('./views/pages/issueDetail/IssueDetail'));
</code></pre>
    <hr>
    <h2><strong>4. Internacionalización</strong></h2>
    <h3><strong>Biblioteca utilizada:</strong> <code inline="">react-i18next</code></h3>
    <h3><strong>Archivos de traducción:</strong></h3>
    <ul>
      <li><strong>Español:</strong> <code inline="">local/es/translation.json</code></li>
      <li><strong>Inglés:</strong> <code inline="">local/en/translation.json</code></li>
    </ul>
    <h3><strong>Ejemplo de uso en componentes:</strong></h3>
    <pre><code class="language-javascript">import { useTranslation } from 'react-i18next';

const { t } = useTranslation();

&lt;h1&gt;{t('Bienvenido al Dashboard')}&lt;/h1&gt;;
</code></pre>
    <h3><strong>Configuración inicial:</strong></h3>
    <p>El archivo <code inline="">i18n.js</code> establece los idiomas predeterminados y las opciones de fallback.</p>
    <hr>
    <h2><strong>5. Instalación y Configuración</strong></h2>
    <ol>
      <li><strong>Instalación del proyecto:</strong>
        <pre><code class="language-bash">git clone &lt;https://github.com/Proyecto-Final-Grupo-8/misw4501-2024-14-proyecto-final-1_grupo-8.git&gt;
cd &lt;project-directory&gt;
npm install
npm start
</code></pre>
      </li>
      <li><strong>Requisitos:</strong> Node.js v16 o superior.</li>
      <li><strong>Entorno de desarrollo:</strong> Vite.</li>
    </ol>
    <hr>
    <h2><strong>6. Despliegue</strong></h2>
    <ol>
      <li><strong>Integración continua:</strong> Configurada mediante GitHub Actions.
        <ul>
          <li>El despliegue automático ocurre cuando el commit incluye la palabra <code inline="">deploy</code>.</li>
        </ul>
      </li>
      <li><strong>Endpoint de la API de producción:</strong><br>
        <code inline="">https://backend-781163639586.us-central1.run.app/api/</code>
      </li>
    </ol>
    <hr>
    <h2><strong>7. Pruebas</strong></h2>
    <ul>
      <li><strong>Herramienta:</strong> Jest</li>
      <li><strong>Cobertura:</strong> Pruebas unitarias implementadas en componentes críticos.</li>
    </ul>
    <hr>
    <h2><strong>8. Ejemplo de Código: Tableros de Control</strong></h2>
    <h3><strong>Gráfico de pastel para métricas de estado</strong></h3>
    <pre><code class="language-javascript">&lt;CChartPie
  data={{
    labels: ['Open', 'Closed', 'Pending'],
    datasets: [
      {
        data: [15, 25, 10],
        backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56'],
      },
    ],
  }}
  options={{
    plugins: {
      legend: { position: 'top' },
    },
  }}
/&gt;
</code></pre>
    <hr>
  </body>

  </html><!--EndFragment-->
</body>

</html>