# Metre – Rails 8.1.2

Este es un backend Rails 8.1.2 (Ruby 4.0.1) con Turbo, Stimulus y un front basado en SCSS + Bootstrap 4, con Sidekiq para todo el trabajo en segundo plano. Sigue estas pautas para toda generación de código.

## General Coding Guidelines

- Usa HTML semántico y limpio en vistas ERB.
- Sigue las convenciones de estilo Ruby: indentación de 2 espacios, snake_case para métodos y variables, constantes en MAYÚSCULAS.
- Mantén los controladores delgados; mueve la lógica de negocio compleja a service objects, modelos o POROs.
- Usa **Strong Parameters** en los controladores y evita lógica compleja en callbacks de ActiveRecord cuando pueda ir a servicios.
- Para código de vistas reutilizable, prioriza `partials` y `view_component` antes que helpers muy grandes.
- Usa I18n para textos y mensajes de validación; no “hardcodees” cadenas en las vistas si pueden ir a locales.
- Respeta las convenciones de Rails para nombres de clases, rutas RESTful y estructura de carpetas.

## Frontend: HTML, CSS y JS

- Las vistas son ERB tradicionales, no React/Vue. Genera `.html.erb` salvo que se indique lo contrario.
- Usa Bootstrap 4 (no Tailwind) para el layout y componentes visuales (`container`, `row`, `col-*`, `btn btn-primary`, etc.).
- El CSS se organiza en SCSS bajo `app/assets/stylesheets`.
  - Añade nuevos estilos en ficheros `.scss` organizados por contexto (p.ej. `users.scss`, `dashboard.scss`) y que luego se importen donde corresponda.
  - Evita estilos inline en las vistas; usa clases Bootstrap y clases propias definidas en SCSS.
- Ten en cuenta que el build de CSS se hace con Sass + PostCSS (autoprefixer) vía `yarn build:css`, por lo que:
  - Usa sintaxis SCSS moderna y anidado razonable.
  - No dependas de Tailwind ni utility-first fuera de Bootstrap.
- El JavaScript se agrupa en `app/javascript` y se bundlea con esbuild mediante el script `yarn build`.
  - Escribe módulos ES6 (`import`/`export`) cuando tenga sentido.
  - Usa Stimulus para interactividad ligada al DOM (controladores bajo `app/javascript/controllers`).
  - Mantén el JS organizado por dominios funcionales y evita archivos gigantes monolíticos.

## Hotwire: Turbo y Stimulus

- Usa Turbo (via `@hotwired/turbo-rails`) para navegación rápida, formularios remotos y actualizaciones de contenido.
  - Prefiere Turbo Frames y Turbo Streams para respuestas parciales dinámicas en lugar de JS inline.
  - Cuando generes nuevas acciones de controlador, piensa si deben devolver HTML completo, un frame o un stream.
- Implementa Stimulus controllers para cualquier comportamiento interactivo o dependiente del DOM.
  - Coloca los controladores en `app/javascript/controllers`, con nombres en PascalCase y targets/values bien definidos.
  - No añadas lógica compleja en `data-action` inline si puede vivir dentro del controlador Stimulus.

## JavaScript Bundling

- El bundling se hace con **esbuild** (no importmap ni Webpacker) usando el script:
  - `yarn build` para generar assets en `app/assets/builds`.
- Cuando añadas nuevas dependencias JS:
  - Instálalas vía `yarn add` y luego impórtalas en la entrada adecuada (por ejemplo, en `app/javascript/application.js` o en un módulo concreto).
  - Evita globales innecesarias; si necesitas exponer algo global, hazlo de forma explícita en el entrypoint.
- Ten en cuenta que se usan varias librerías existentes:
  - Bootstrap 4, jQuery, FullCalendar, Chart.js, Tippy.js, Flatpickr, Stimulus, Turbo, etc.
  - Reutiliza estas librerías antes de introducir nuevas para la misma función.

## Background Jobs

- Todo trabajo en segundo plano se hace con **Sidekiq** (no Solid Queue).
  - Define jobs como clases que incluyen `Sidekiq::Worker` o usan `ActiveJob` configurado con adaptador Sidekiq.
  - Para tareas periódicas, utiliza `sidekiq-cron` conforme a la configuración existente.
- No introduzcas otros sistemas de colas ni adaptadores de background jobs sin indicación expresa.

## Base de Datos y Persistencia

- Usa PostgreSQL como base de datos principal en los entornos reales.
- Sigue convenciones de Rails para migraciones:
  - Crea migraciones explícitas para cambios de esquema y evita modificaciones en caliente.
  - Usa índices adecuados en columnas utilizadas para búsquedas, foreign keys y filtros frecuentes.
- Para paginación, utiliza **kaminari** ya incluido en el proyecto.
- Para búsquedas full-text sofisticadas, utiliza **pg_search** según el patrón ya usado en el proyecto.

## Integraciones y Gems Clave

- Reutiliza las gems ya presentes cuando añadas nuevas funcionalidades relacionadas:
  - Autorización: `cancancan`.
  - Serialización JSON: `active_model_serializers` o `oj_serializers` según el caso.
  - Tagging: `acts-as-taggable-on`.
  - Auditoría de cambios: `paper_trail` (+ `paper_trail-globalid`).
  - Almacenamiento de archivos: Active Storage con `image_processing` y `aws-sdk-*`.
  - Feature flags: `flipper` con `flipper-active_record` y `flipper-ui`.
- Para trabajo con dinero y pagos:
  - Usa `money` y `money-rails` para cantidades monetarias.
  - Usa `stripe` para cobros por tarjeta e `candy_check` para pagos in-app.
- Para envío de emails:
  - Reutiliza la configuración existente con `premailer-rails`, `mailgun_rails` y `aws-actionmailer-ses` según el contexto.
  - Los emails HTML deben ser responsive y, cuando aplique, apoyarse en `bootstrap-email`.

## Testing y Calidad

- Para tests, utiliza RSpec (`rspec-rails`) como framework principal.
  - Usa `factory_bot_rails` para crear datos de prueba.
  - Apóyate en `shoulda-matchers` para validaciones y asociaciones.
- Configura y respeta:
  - `standard` y `standard-rails` para estilo Ruby.
  - `erb_lint` para vistas ERB.
  - `eslint` / `neostandard` para JS y `stylelint` para SCSS.
- Cuando añadas código nuevo, incluye specs relevantes (models, services, controllers, system) y, cuando aplique, actualiza cobertura (SimpleCov).

## Performance y Escalado

- Para performance de consultas, usa:
  - `bullet` para detectar N+1.
  - `rack-mini-profiler` en desarrollo cuando necesario.
- En producción:
  - Sidekiq debe utilizar Redis conforme a la configuración existente (`redis`, `redis-mutex`).
  - Aprovecha `judoscale-rails` y `judoscale-sidekiq` donde ya estén configurados.
  - Usa `dalli` para cacheo (memcached) según la configuración actual de entorno.

## Estilo de Código y Organización

- Sigue el patrón de **service objects** para lógica que no pertenece a modelos ni controladores.
  - Colócalos en `app/services` (o carpeta equivalente) con nombres claros como `Something::DoSomething`.
- Usa **ViewComponents** (`view_component`) para componentes de interfaz reutilizables y con lógica propia.
- Mantén las rutas RESTful y limita las rutas custom a casos bien justificados.
- Evita duplicar lógica: si una regla de negocio se repite en controladores/vistas, probablemente deba ir a un service o modelo.

## Hotwire y UI Avanzada

- Para autocompletados y listas interactivas, prioriza:
  - Hotwire Combobox (`hotwire_combobox` / `@josefarias/hotwire_combobox`) donde ya esté en uso.
  - Los componentes de Bootstrap (selects, modals, tooltips) combinados con Stimulus.
- Para tablas y listados:
  - Reutiliza `bootstrap-table` y/o paginación con Kaminari.
  - Usa Turbo Streams para actualizaciones parciales (paginación, filtros, acciones inline).