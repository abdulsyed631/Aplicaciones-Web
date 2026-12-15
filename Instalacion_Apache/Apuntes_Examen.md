# Paso 1 Instalacion Apache

sudo apt-get update && sudo apt-get install -y apache2


<img width="955" height="98" alt="instalacion apache" src="https://github.com/user-attachments/assets/af4b7382-5740-45d2-bebf-0c90d2c0b3a1" />



Ahora crear archivos necesarios (Ejemplo ahora creo (WEB) y (INTRANET) ) 

sudo mkdir -p /var/www/smr/web /var/www/smr/intranet
# para verifcar que estan creadas
ls -ld /var/www/smr/web /var/www/smr/intranet

<img width="846" height="225" alt="image" src="https://github.com/user-attachments/assets/c7012c9b-5c35-4602-9b3c-7d65a01bf55c" />

# Escribir en los archivo de ( Web )

sudo nano /var/www/smr/web/index.html
<img width="787" height="59" alt="image" src="https://github.com/user-attachments/assets/94a1b06a-a503-4d53-b1df-0b3d4f2104e3" />

# Escribir en los Archivos de ( intranet )

<img width="835" height="56" alt="image" src="https://github.com/user-attachments/assets/f488a517-6ada-46dd-a15f-3d3d2dd10f37" />

# Verificamos 
<img width="537" height="137" alt="image" src="https://github.com/user-attachments/assets/20356759-c860-4f62-95d7-089b8cc96bc2" />

# Paso 2 Instalar Utils y Crear .htpasswd User
Instalar apache2-utils
```
sudo apt-get install -y apache2-utils
```

