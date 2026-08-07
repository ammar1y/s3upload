

# s3upload

<br>
<div style="text-align:center;"><img src="./logo.svg" width=500></div>
<br>

Con este sencillo programa, puedes subir múltiples archivos a la vez a Amazon Web Services(AWS) S3 usando un solo comando. Sube los archivos, los hace públicos y luego imprime sus URL.

s3upload está escrito en Python3 y utiliza [Boto 3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) para interactuar con AWS S3.

## Requisitos

Este programa requiere Python3 con las siguientes bibliotecas:

- Boto 3: instálalo con `pip install boto3`.

- requests: instálalo con `pip install requests`.

### Credenciales de AWS

Para que s3upload pueda conectarse a tu cuenta de AWS, necesitas agregar tus credenciales de AWS. Es un proceso sencillo.

1. Ve a la [Consola de AWS IAM](https://console.aws.amazon.com/iam/home). 

2. Crea un nuevo usuario o usa uno existente. 

3. Genera un nuevo conjunto de claves para el usuario.

4. Crea un archivo llamado `credentials` en el directorio `~/.aws/` (Crea `~/.aws/` si aún no existe).

5. Coloca lo siguiente en el archivo `credentials`:

```
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```
¡Listo!

### Hacer el archivo ejecutable

Después de descargar el archivo `s3upload` desde este repositorio, hazlo ejecutable usando el comando:

```
chmod +x s3upload
```

y luego colócalo en `/usr/local/bin` (o [cualquier ruta en tu variable `$PATH`](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them)) para que puedas invocarlo directamente desde la línea de comandos.

## Uso

```
s3upload LOCAL_DIRECTORY BUCKET_NAME [-d DEST_DIRECTORY] [-ext FILES_EXTENSIONS]
```

donde:

- LOCAL_DIRECTORY es la ruta al directorio local
que contiene los archivos locales a transferir.

- BUCKET_NAME es el nombre del bucket de destino de S3.

- DEST_DIRECTORY (opcional) es la ruta dentro del bucket de destino
a la que se deben transferir los archivos. Ten en cuenta que
no debe comenzar con '/'. Si no se especifica, 
los archivos se subirán al directorio principal del bucket.

- FILES_EXTENSION (opcional) son las extensiones de los archivos en
LOCAL_DIRECTORY que necesitan ser transferidos. Las extensiones
deben estar separadas únicamente por ','. Si FILES_EXTENSION no se
especifica, se subirán todos los archivos del directorio
(excepto los cuyos nombres comienzan con '.').

Este programa solo sube archivos; se ignoran las carpetas.

>Rodea todos los argumentos con comillas, como se muestra
en el ejemplo a continuación.

## Ejemplo

```
s3upload "/Users/abc/xyz/" "bucket_3" -d "2018/Nov/" -ext "png,csv"
```

Esto subirá todos los archivos png y csv en el directorio local 'xyz' al directorio '2018/Nov/' dentro de bucket_3.

## Licencia

Mi trabajo está licenciado bajo MIT.
Copyright (c) 2018 Ammar Alyousfi
