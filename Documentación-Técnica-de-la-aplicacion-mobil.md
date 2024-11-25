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
C:.
|   App.js
|   app.json
|   babel.config.js
|   docker-compose.yml
|   Dockerfile
|   eas.json
|   i18n.js
|   package-lock.json
|   package.json
|   README.md
|   yarn.lock    
+---app
|   |   index copy.jsx
|   |   index.jsx
|   |   _layout.jsx
|   +---(auth)
|   |       sign-in.jsx
|   |       sign-up.jsx
|   |       TestComponent.jsx
|   |       _layout.jsx
|   +---(tabs)
|   |   |   chat.jsx
|   |   |   home.jsx
|   |   |   issues.jsx
|   |   |   profile.jsx
|   |   |   _layout.jsx
|   |   +---incident
|   |   |       [id].jsx
|   |   \---__tests__
|   |           _layout-test.jsx
|   \---search
|           [query].jsx
+---assets
+---components
+---constants 
+---contexts
|       AuthContext.js 
+---local
|       en.json
|       es.json
+---navigation
|       AppNavigator.jsx 
\---services
        ApiProvider.js
        GrapQLProvider.js
</code></pre>
    <hr>
    <h2><strong>3. Configuración
