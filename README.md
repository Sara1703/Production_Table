# CONTRAPLANO

CONTRAPLANO es una aplicación web interactiva que presenta de forma visual e inclusiva el proceso de producción audiovisual. El proyecto representa una mesa de producción con etapas, roles, personajes participantes y recursos de accesibilidad para promover una producción cinematográfica más diversa y accesible.

Desarrollado como iniciativa conjunta de la Universidad del Valle y la Universidad Autónoma de Occidente.

## Características

- Escena tridimensional construida con React Three Fiber y Three.js.
- Representación interactiva de las etapas de producción audiovisual:
  - Desarrollo y preproducción.
  - Rodaje.
  - Posproducción.
  - Distribución y exhibición.
- Fichas informativas sobre roles habituales, barreras y apoyos propuestos.
- Representaciones de personas con discapacidad visual, auditiva y motriz, así como personas que usan comunicación aumentativa y alternativa.
- Entrevistas relacionadas disponibles en ventanas modales.
- Descarga de la caracterización de la población participante y de los lineamientos de accesibilidad.
- Navegación por teclado, controles con etiquetas y anuncios accesibles.
- Diseño basado en React, Vite y componentes web interactivos.

## Tecnologías

- React 19
- Vite 8
- React Three Fiber
- Drei
- Three.js
- React Router
- React Three A11y
- GSAP y React Spring
- Oxlint

## Requisitos

- Node.js 18 o superior.
- npm.

## Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Sara1703/Production_Table.git
   cd Production_Table
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:

   ```bash
   npm run dev
   ```

4. Abre la dirección mostrada por Vite, normalmente:

   ```text
   http://localhost:5173
   ```

## Comandos disponibles

```bash
npm run dev      # Ejecuta el entorno de desarrollo.
npm run build    # Genera la versión de producción.
npm run preview  # Previsualiza el resultado de la compilación.
npm run lint     # Ejecuta Oxlint sobre el proyecto.
```

## Estructura del proyecto

```text
public/
  environment/       Entornos HDR utilizados en la escena.
  models-3d/         Modelos GLB y recursos gráficos.
  pdf/               Caracterización y lineamientos descargables.

src/
  Objects/           Modelos y objetos tridimensionales.
  People3d/          Representaciones tridimensionales de participantes.
  ProductionTable/   Componente principal de la experiencia.
  lights/            Configuración de iluminación.
  panels/            Fichas informativas y reproductor de video.
  route/             Configuración de rutas.
  main.jsx           Punto de entrada de React.
```

## Arquitectura del programa

CONTRAPLANO utiliza una arquitectura modular basada en componentes de React. Vite administra el proceso de desarrollo y la compilación; React mantiene el estado de la interfaz y React Three Fiber representa la experiencia tridimensional dentro de un elemento `Canvas`.

```mermaid
flowchart TD
    A[main.jsx<br/>Entrada de React] --> B[PTable.jsx<br/>Componente principal]
    B --> C[React Three Fiber<br/>Canvas 3D]
    B --> D[Estado de interacción]

    C --> E[Etapas 3D]
    C --> F[Personajes 3D]
    C --> G[Mesa y recursos 3D]
    C --> H[Iluminación y entorno]

    E --> I[Eventos hover, foco y clic]
    F --> I
    G --> I

    I --> J[anunciar / openPanel]
    J --> K[DataPanels.jsx<br/>Información por clave]
    J --> L[InfoPanels.jsx<br/>Panel modal]
    J --> M[A11yAnnouncer<br/>Anuncios accesibles]

    L --> N[VideoModal.jsx<br/>Entrevistas]
    L --> O[Recursos PDF]
```

### Componentes principales

- **`main.jsx`** configura el enrutador del navegador y monta la aplicación en el elemento `root`.
- **`ProductionTable/PTable.jsx`** coordina la escena, el estado activo, los paneles, los anuncios y el reproductor de video.
- **`Objects/`** contiene los objetos tridimensionales de las etapas y los recursos de producción.
- **`People3d/`** contiene los modelos y comportamientos de los personajes participantes.
- **`lights/`** centraliza la configuración de luces utilizadas por la escena.
- **`panels/DataPanels.jsx`** funciona como origen de datos para títulos, contenidos, roles, entrevistas y documentos.
- **`panels/InfoPanels.jsx`** presenta el contenido seleccionado en diálogos modales, controla el cierre y restaura el foco.
- **`panels/Video.jsx`** muestra las entrevistas alojadas en YouTube dentro de un modal.
- **`route/Route.jsx`** contiene la configuración relacionada con el enrutamiento cuando se utiliza como módulo independiente.

> Nota: en la implementación actual, el montaje de React Three Fiber y el enrutador se realizan directamente desde `main.jsx`; `App.jsx` no participa actualmente en el montaje principal.

### Flujo de interacción

1. El usuario mueve el cursor, navega con el teclado o selecciona un objeto 3D.
2. Los componentes 3D envían una clave, como `desarrollo`, `rodaje`, `visual` o `recurso`, mediante las funciones `anunciar` u `openPanel`.
3. `PTable.jsx` actualiza el tooltip, el anuncio accesible o el panel activo.
4. `DataPanels.jsx` consulta la información asociada a esa clave.
5. `InfoPanels.jsx` muestra la ficha correspondiente y permite abrir entrevistas o descargar documentos.
6. `Video.jsx` abre el video seleccionado y se cierra con el botón o la tecla Escape.

### Gestión de estado

La aplicación no utiliza una biblioteca global de estado. El estado se administra principalmente dentro de `PTable.jsx` mediante hooks de React:

- `panelActivo`: identifica la ficha informativa abierta.
- `modalAbierto`: identifica la ficha institucional abierta.
- `videoAbierto`: contiene el identificador y el título del video seleccionado.
- `tooltip` y `mousePos`: controlan el tooltip que sigue al cursor.
- `anuncio`: alimenta la región live usada para anunciar elementos accesibles.
- `mesaActiva`: resalta el conjunto de personajes cuando se interactúa con la mesa.

Los objetos individuales mantienen estados locales temporales, como `hovered`, para modificar su escala o el cursor.

### Capas de datos y recursos

Los datos editoriales están separados del componente visual:

- Textos, roles y información de los personajes: `DataPanels.jsx`.
- Modelos GLB y recursos gráficos: `public/models-3d/`.
- Entornos HDR: `public/environment/`.
- Caracterización y lineamientos: `public/pdf/`.
- Entrevistas: identificadores de videos de YouTube almacenados en `DataPanels.jsx`.

### Arquitectura de accesibilidad

La interacción accesible se integra en dos niveles:

- **React Three A11y** permite asignar roles, descripciones y acciones a objetos 3D.
- **Interfaces DOM** complementan los objetos 3D con botones visibles, regiones live, etiquetas ARIA, diálogos modales y gestión de enfoque.

Al abrir un panel se guarda el elemento enfocado y, al cerrarlo, el enfoque puede restaurarse al elemento que inició la interacción. Las ventanas modales admiten cierre con Escape y separan el comportamiento de la escena.


## Accesibilidad

La interfaz incorpora textos alternativos, controles accesibles mediante teclado, estados anunciados con regiones live y diálogos con gestión de enfoque. Las etiquetas de los elementos tridimensionales permiten reconocer y seleccionar las etapas y los personajes participantes.

## Recursos incluidos

- Caracterización completa de la población participante.
- Lineamientos de accesibilidad para la producción audiovisual.
- Entrevistas relacionadas con guion, dirección, producción, fotografía y dirección artística.

## Autores

### Universidad del Valle

- Paola J. Rodríguez C., Escuela de Ingeniería de Sistemas y Computación.
- Javier M. Reyes V., Departamento de Diseño.
- John A. Sanabria O., Escuela de Ingeniería de Sistemas y Computación.

### Universidad Autónoma de Occidente

- Natalia Campo Castro, Escuela de Cine y Comunicación Digital.

## Licencia

Este proyecto está licenciado bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para conocer los términos completos.
