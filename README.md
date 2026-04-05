# Instalación de n8n en Docker Compose con Python configurado

## Introducción

Si desplegamos n8n usando su contenedor oficial por defecto, este **no incluye la configuración necesaria para ejecutar Python** desde el nodo `Code`. Esto se debe a que el *task runner* no viene habilitado.

Para solucionar esto, debemos configurar n8n con **runners externos**, lo que nos permitirá ejecutar código Python correctamente dentro de nuestros flujos.

---

## Docker Compose

A continuación, utilizaremos el siguiente archivo `docker-compose.yml`:

```yaml
services:
  n8n:
    image: n8nio/n8n:nightly
    container_name: n8n-main
    environment:
      - N8N_RUNNERS_ENABLED=true
      - N8N_RUNNERS_MODE=external
      - N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0
      - N8N_RUNNERS_AUTH_TOKEN=your-secret-here
      - N8N_NATIVE_PYTHON_RUNNER=true
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n

  task-runners:
    image: n8nio/runners:1.111.0
    container_name: n8n-runners
    environment:
      - N8N_RUNNERS_TASK_BROKER_URI=http://n8n-main:5679
      - N8N_RUNNERS_AUTH_TOKEN=your-secret-here
    depends_on:
      - n8n

volumes:
  n8n_data:
```

---

## Explicación de configuraciones importantes

### Servicio `n8n`

* **N8N_RUNNERS_ENABLED=true**
  Habilita el sistema de *task runners* en n8n.

* **N8N_RUNNERS_MODE=external**
  Indica que los runners estarán en un contenedor separado.

* **N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0**
  Permite que n8n escuche conexiones externas del runner.

* **N8N_RUNNERS_AUTH_TOKEN**
  Token compartido entre n8n y los runners para autenticación. Debe ser el mismo en ambos servicios.

* **N8N_NATIVE_PYTHON_RUNNER=true**
  Activa el soporte nativo para ejecutar Python desde el nodo `Code`.

* **Puerto 5678**
  Es el puerto donde podrás acceder a la interfaz web de n8n.

---

### Servicio `task-runners`

* **Imagen `n8nio/runners`**
  Contenedor encargado de ejecutar las tareas externas (como Python).

* **N8N_RUNNERS_TASK_BROKER_URI**
  URL interna para comunicarse con n8n.

* **N8N_RUNNERS_AUTH_TOKEN**
  Debe coincidir con el configurado en el servicio principal.

* **depends_on**
  Asegura que n8n se inicie antes que los runners.

---

## Ejecución

1. Crea un archivo llamado `docker-compose.yml` con el contenido anterior.
2. Abre una terminal en la carpeta donde se encuentra el archivo.
3. Ejecuta el siguiente comando:

```bash
docker compose up
```

---

## Resultado

Una vez levantados los contenedores:

* Podrás acceder a n8n en: [http://localhost:5678](http://localhost:5678)
* Tendrás habilitada la ejecución de Python en el nodo `Code`.

---

## Notas finales

* Cambia `your-secret-here` por un token seguro.
* Puedes ejecutar en segundo plano usando:

```bash
docker compose up -d
```

Con esto ya tendrás n8n funcionando con soporte para Python listo para usar 🚀

