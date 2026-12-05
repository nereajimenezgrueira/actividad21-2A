# actividad21-2A · Blog Jekyll con el tema Lagrange
## Nerea Jiménez Grueira

En esta actividad se realizó el despliegue de un sitio web estático con Jekyll y con el tema Lagrange.  
Ahora se debe desplegar ese blog en AWS Amplify.

## Pasos para realizar el ejercicio 2B.

### 1. Preparar el repositorio

El Ejercicio2A se compila en local y con la salida en una carpeta llamada **docs**, y todo se publica desde la rama **main**. Para evitar que el sitio que se desplegó en GitHub Pages en el ejercicio anterior se rompa, se crea otro fichero aparte que se superpone del principal.

1. Crear `_config.aws.yml` con `baseurl: ""` (en Amplify el sitio está en la raíz; la `url` se completa cuando Amplify dé el dominio), la salida en `_site` y `vendor/` en `exclude:` para que Jekyll no procese las gemas de `vendor/bundle`:
   ```yaml
   baseurl: ""
   url: ""
   destination: _site
   exclude:
     - vendor/
     - docs/
   ```
2. Crear `amplify.yml` en la raíz (el build carga las dos configuraciones):
   ```yaml
   version: 1
   frontend:
     phases:
       preBuild:
         commands:
           - ruby -v
           - gem install bundler
           - bundle config set path 'vendor/bundle'
           - bundle install
       build:
         commands:
           - JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml
     artifacts:
       baseDirectory: _site
       files:
         - '**/*'
     cache:
       paths:
         - 'vendor/**/*'
   ```
3. Subir los cambios:
   ```bash
   git add . && git commit -m "Ejercicio 2B: configuración para Amplify" && git push origin main
   ```

### 2. Crear la app en Amplify

1. **Amplify → Crear aplicación → GitHub**, autorizar y elegir el repositorio `actividad21-2A` y la rama `main`.
2. Comprobar que Amplify ha leído `amplify.yml` y que el directorio de salida es `_site`.
3. **Guardar e implementar** y seguir las fases **Provision → Build → Deploy** en el log.
4. Abrir `https://main.XXXX.amplifyapp.com`, actualizar la `url` en `_config.aws.yml` (aquí, la del dominio de Amplify), hacer `git push` y comprobar que se despliega solo.

## Compilar en local

```bash
bundle install
bundle exec jekyll build                         # 2A: salida en docs/
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml   # 2B: salida en _site/
```