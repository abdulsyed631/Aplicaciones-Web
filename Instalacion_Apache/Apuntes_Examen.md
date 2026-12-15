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

-----------------------
Create Folders and HTML Pages

# Create directories
sudo mkdir -p /var/www/lab3/publico /var/www/lab3/intranet /var/www/lab3/extra8989 /var/www/extra9999

# Create sample HTML files
echo "<h1>Inicio Publico Lab3</h1>" | sudo tee /var/www/lab3/publico/index.html
echo "<h1>Pagina Info Lab3</h1>" | sudo tee /var/www/lab3/publico/info.html
echo "<h1>Portal Privado Lab3</h1>" | sudo tee /var/www/lab3/intranet/portal.html
echo "<h1>Puerto 8989 Lab3</h1>" | sudo tee /var/www/lab3/extra8989/index.html
echo "<h1>Puerto 9999 Activo</h1>" | sudo tee /var/www/extra9999/index.html


3. Configure Basic Authentication (.htpasswd)

Create the password file and first user (use -c only for the first user; omit -c when adding more users later):

sudo htpasswd -c /etc/apache2/.htpasswd adminlab


Verify the user was created:

cat /etc/apache2/.htpasswd


4. Open Custom Ports in ports.conf

Apache only listens on port 80 by default. Add a Listen directive for every custom port in /etc/apache2/ports.conf:

sudo nano /etc/apache2/ports.conf


Ensure all required ports are present:

Listen 80
Listen 8181
Listen 9191
Listen 8989
Listen 9999


Verify active Listen lines:

grep -E "^Listen" /etc/apache2/ports.conf


5. VirtualHost Configurations (/etc/apache2/sites-available/)

Important: Configuration files inside /etc/apache2/sites-available/ must end with .conf for a2ensite to recognize them.

Option A: Multi-Port Configuration (/etc/apache2/sites-available/lab3.conf)

# Public Site (Port 8181)
<VirtualHost *:8181>
    ServerName www.lab3.local
    DocumentRoot /var/www/lab3/publico
    DirectoryIndex index.html
</VirtualHost>

# Password-Protected Intranet (Port 9191)
<VirtualHost *:9191>
    ServerName www.lab3.local
    DocumentRoot /var/www/lab3/intranet
    DirectoryIndex portal.html

    <Directory /var/www/lab3/intranet>
        AuthType Basic
        AuthName "Intranet Lab3"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>

# Extra Lab3 Site (Port 8989)
<VirtualHost *:8989>
    ServerName www.lab3.local
    DocumentRoot /var/www/lab3/extra8989

    <Directory /var/www/lab3/extra8989>
        Require all granted
    </Directory>
</VirtualHost>


Option B: Separate Site File (/etc/apache2/sites-available/puerto9999.conf)

<VirtualHost *:9999>
    ServerName www.puerto9999.local
    DocumentRoot /var/www/extra9999

    <Directory /var/www/extra9999>
        Require all granted
    </Directory>
</VirtualHost>


6. Enable Sites, Validate Syntax & Restart Apache

# Enable custom sites and disable default welcome site
sudo a2ensite lab3.conf
sudo a2ensite puerto9999.conf
sudo a2dissite 000-default.conf

# Check configuration syntax before restarting
sudo apachectl configtest

# Apply changes
sudo systemctl restart apache2
sudo systemctl is-active apache2


