# Paso 1 Instalacion Apache

```sudo apt-get update && sudo apt-get install -y apache2```

```systemctl is-active apache2```


``` OR sudo apt-get update && sudo apt-get install -y apache2 apache2-utils ```


<img width="955" height="98" alt="instalacion apache" src="https://github.com/user-attachments/assets/af4b7382-5740-45d2-bebf-0c90d2c0b3a1" />



Ahora crear archivos necesarios (Ejemplo ahora creo (WEB) y (INTRANET) ) 

```sudo mkdir -p /var/www/smr/web /var/www/smr/intranet```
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
Y despues Crear Usario  ``Alumno`` con commando -
```
sudo htpasswd -c /etc/apache2/.htpasswd abdullah
```
<img width="614" height="165" alt="image" src="https://github.com/user-attachments/assets/ae93d98f-51fd-417c-96ab-d0df9ce15525" />
<img width="851" height="65" alt="image" src="https://github.com/user-attachments/assets/9945e431-e02d-4dd3-ab64-4b991f1b34ff" />

password is 1234 username is abdullah 

<img width="888" height="103" alt="image" src="https://github.com/user-attachments/assets/cdc8e240-8466-4f59-86cd-82d7dcd0a95b" />

# Acordar para crear usario y poner contrasena 
entra en `` /etc/apache2/.htpasswd (__Y poner el usaruo que quieres__  ) ``

# Paso 3 Anadir port 9999 in nano o cual quere numero que pida 

para configurar eso entramos en el 
```
sudo nano /etc/apache2/ports.conf
```
Y anadimos el listen y puerto done queremos usar en ese caso ponemos 9999

<img width="850" height="301" alt="image" src="https://github.com/user-attachments/assets/a00979af-e9ab-4737-97e7-8f00407acb2e" />

guardamos y salimos

```
no nesesary justr to verify grep -E "^Listen" /etc/apache2/ports.conf
```

# PASO 4 Write smr.conf in nano 
abre 
```
sudo nano /etc/apache2/sites-available/__smr__.conf
```
```Dont write smr its example write what ever is your folder name``` 
<img width="872" height="362" alt="image" src="https://github.com/user-attachments/assets/2ff6e8ab-d89a-4b22-99c1-d49f67cafd2d" />
y pegamos esto 

# PASO 5 Enable el SITE 
Run this
```systemctl reload apache2```
```
sudo a2ensite __smr.conf__
sudo a2dissite 000-default.conf
sudo apachectl configtest
sudo systemctl restart apache2

```
Write a2ensute of your .conf folder

B) Por nombre, desde una segunda VM
Como en el anfitrión no tenéis permisos para editar el fichero hosts, hacedlo en otra VM donde sí seáis
administradores (debe estar en la misma red que la primera):

```
sudo nano /etc/hosts
``` 
Añadid una línea con la IP de la primera VM y el nombre:
```
192.168.56.10          www.smr.com
```



verificacions 
``` sudo apachectl configtest ```
``` sudo systemctl is-active apache2 ```
<img width="829" height="216" alt="image" src="https://github.com/user-attachments/assets/8af4b132-ae10-4039-8488-127ea4bbf298" />

<img width="787" height="372" alt="image" src="https://github.com/user-attachments/assets/bd1c2896-29fc-4aa0-b7c4-1408e1621cd6" />
<img width="836" height="199" alt="image" src="https://github.com/user-attachments/assets/f39c21f7-4781-4d1d-a26c-52b83e16194f" />



---------

#

and if 1 folder 2 files then 
<img width="904" height="209" alt="image" src="https://github.com/user-attachments/assets/5eda0794-6e91-4379-a7ff-edac337d1792" />
<img width="434" height="239" alt="image" src="https://github.com/user-attachments/assets/67ec8b11-e297-4cfd-a05d-274774ea190a" />



