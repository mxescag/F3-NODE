# Actividad DAW - F3-NODE

## Captura del estado de los servicios

![Estado servicios en Docker](img/estado-servicios-docker.png)

## Interpretación de los puertos

## Validación de Nginx

![Validación Nginx](img/validacion-nginx.png)

## Captura del formulario y saludo personalizado

![Welcome App](img/welcome-app.png)

![Saludo personalizado](img/saludo-app.png)

## Respuesta de `/health`

![Validación health](img/validacion-health.png)

## Peticiones HTTP

`curl -I http://localhost:8080/style.css`

```http
HTTP/1.1 200 OK
Server: nginx/1.28.3
Date: Mon, 14 Dec 2026 07:22:25 GMT
Content-Type: text/css; charset=UTF-8
Content-Length: 1024
Connection: keep-alive
X-Powered-By: Express
Accept-Ranges: bytes
Cache-Control: public, max-age=0
Last-Modified: Wed, 09 Dec 2026 09:13:54 GMT
ETag: W/"400-1a25a14ac50"

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 20px;
    font-family: system-ui, sans-serif;
    background: linear-gradient(135deg, #0f172a, #134e4a);
    color: #e2e8f0;
}

.card {
    width: min(100%, 440px);
    padding: 32px;
    background: #1e293b;
    border: 1px solid #475569;
    border-radius: 20px;
    box-shadow: 0 16px 40px #0005;
    text-align: center;
    overflow-wrap: anywhere;
}

h1 {
    color: #5eead4;
}

.tag {
    color: #94a3b8;
    font-size: .85rem;
}

form {
    display: grid;
    gap: 12px;
    text-align: left;
}

input,
button,
.button {
    padding: 12px;
    border-radius: 8px;
    font: inherit;
}

input {
    width: 100%;
    border: 1px solid #94a3b8;
}

button,
.button {
    background: #5eead4;
    color: #0f172a;
    border: 0;
    font-weight: bold;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
}

button:hover,
.button:hover {
    background: #99f6e4;
}
```

---

`curl -i -d "nombre=DAW" http://localhost:8080/saludo`

```
HTTP/1.1 200 OK
Server: nginx/1.28.3
Date: Mon, 14 Dec 2026 07:23:57 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 481
Connection: keep-alive
X-Powered-By: Express
ETag: W/"1e1-1Qe0qJjdOGosBZhd0uCshD0jTRc"

<!DOCTYPE html>
  <html lang="es">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>Welcome App</title>
      <link rel="stylesheet" href="/style.css">
    </head>
    <body>
      <main class="card">
        <p class="tag">F3 | DAW</p>
        <h1>¡Bienvenido/a, DAW!</h1>
        <p>Petición procesada por Express.</p>
        <a class="button" href="/">Volver</a>
      </main>
    </body>
</html>
```

---

`curl -i -d "nombre=" http://localhost:8080/saludo`

```
HTTP/1.1 400 Bad Request
Server: nginx/1.28.3
Date: Mon, 14 Dec 2026 07:24:55 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 493
Connection: keep-alive
X-Powered-By: Express
ETag: W/"1ed-DR/3AUht+LFvkp0aX8nUItga1JY"

<!DOCTYPE html>
  <html lang="es">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>Welcome App</title>
      <link rel="stylesheet" href="/style.css">
    </head>
    <body>
      <main class="card">
        <p class="tag">F3 | DAW</p>
        <h1>Introduce un nombre de entre 1 y 60 caracteres.</h1>
        <p>Revisa el nombre.</p>
        <a class="button" href="/">Volver</a>
      </main>
    </body>
</html>
```

---

`curl -i http://localhost:8080/noexiste`

```
HTTP/1.1 404 Not Found
Server: nginx/1.28.3
Date: Mon, 14 Dec 2026 07:25:43 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 147
Connection: keep-alive
X-Powered-By: Express
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Error</title>
</head>
<body>
<pre>Cannot GET /noexiste</pre>
</body>
</html>
```

---

## Comparación del acceso externo e interno de las cabeceras recibidas por Express

**Desde el anfitrión:**

`curl -i http://localhost:8080/health`

```
HTTP/1.1 200 OK
Server: nginx/1.28.3
Date: Mon, 14 Dec 2026 07:33:17 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 32
Connection: keep-alive
X-Powered-By: Express
ETag: W/"20-L2kZmqWKAQJ2byk6neJ2F4+3c2s"

{"status":"ok","service":"node"}
```

---

`curl -i http://localhost:3000/health`

```
curl: (7) Failed to connect to localhost port 3000 after 0 ms: Couldn't connect to server
```

---

**Desde el contenedor Nginx:**

`docker compose exec web wget -qO- http://app:3000/health`

```json
{"status":"ok","service":"node"}
```

---

## Comparación de los valores JSON devueltos por Express

| Cabecera          | Mediante Nginx | Directamente |
|-------------------|----------------|--------------|
| Host              | localhost      | app:3000     |
| X-Real-IP         | 172.25.0.1     | null         |
| X-Forwarded-For   | 172.25.0.1     | null         |
| X-Forwarded-Proto | http           | null         |


## Finalidad de las cuatro directivas `proxy_set_header`

- `Host $host`: envía el dominio solicitado por el cliente (localhost) en lugar del nombre interno del servidor (app:3000). Permite al backend conocer el host original.
- `X-Real-IP $remote_addr`: añade la dirección IP real del cliente. Sin ella, la aplicación solo vería la IP de Nginx.
- `X-Forwarded-For $proxy_add_x_forwarded_for`: mantiene una cadena con las IPs que han participado en el reenrutamiento. Es útil cuando existen varios proxies.
- `X-Forwarded-Proto $scheme`: indica el protocolo original usado por el cliente, como http o https, aunque Nginx se conecte internamente a la aplicación por HTTP.


## Logs en tiempo real

| Comando                                                  | Servicio que recibe la petición   | Método y ruta | Código HTTP |
|----------------------------------------------------------|-----------------------------------|---------------|-------------|
| curl -i http://localhost:8080/health                     | Nginx (web) y luego Express (app) | GET /health   | 200         |
| curl -i -d "nombre=DAW" http://localhost:8080/saludo     | Nginx (web) y luego Express (app) | POST /saludo  | 200         |
| curl -i http://localhost:8080/noexiste                   | Nginx (web) y luego Express (app) | GET /noexiste | 404         |
| docker compose exec web wget -qO- http://app:3000/health | Express (app) directamente        | GET /health   | 200         |

La última petición solo genera un registro en Express porque `wget` contacta directamente a `app:3000` desde el contenedor web: no pasa por el servidor Nginx, aunque el comando se ejecute dentro de ese contenedor.

