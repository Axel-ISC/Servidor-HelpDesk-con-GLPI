# Servidor-HelpDesk-con-GLPI
Este proyecto implementa un **sistema de gestión de soporte técnico (HelpDesk)** usando **GLPI** sobre **Ubuntu Server**, integrando los servicios web necesarios (Apache, PHP y MariaDB) y prácticas de respaldo.  ---

## 🚀 Objetivo
Implementar una plataforma de soporte interno que permita registrar incidencias, asignar técnicos, documentar soluciones y gestionar el ciclo de vida de los tickets en un entorno realista de TI.

---

## 🧩 Tecnologías utilizadas
- **Ubuntu Server 22.04 LTS**
- **Apache2**
- **PHP 8.x**
- **MariaDB / MySQL**
- **GLPI 10.x**
- **rsync** (para backups)
- **cron** (para tareas automáticas)

---

## ⚙️ Instalación paso a paso

### 1️⃣ Preparación del entorno
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mariadb-server php php-mysql php-xml php-curl php-gd php-cli php-ldap php-zip php-intl php-bz2 php-mbstring php-common php-bcmath unzip wget -y
2️⃣ Configuración de la base de datos
bash
Copy code
sudo mysql -u root -p
CREATE DATABASE glpi CHARACTER SET utf8mb4;
CREATE USER 'glpiuser'@'localhost' IDENTIFIED BY 'TuPasswordFuerte';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpiuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
3️⃣ Instalación de GLPI
bash
Copy code
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/10.0.17/glpi-10.0.17.tgz
tar -xvzf glpi-10.0.17.tgz
sudo mv glpi /var/www/html/
sudo chown -R www-data:www-data /var/www/html/glpi
sudo chmod -R 755 /var/www/html/glpi
4️⃣ Configurar Apache
bash
Copy code
sudo nano /etc/apache2/sites-available/glpi.conf
Agrega:

apache
Copy code
<VirtualHost *:80>
    DocumentRoot /var/www/html/glpi
    ServerName glpi.local
    <Directory /var/www/html/glpi>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
Luego ejecuta:

bash
Copy code
sudo a2ensite glpi.conf
sudo systemctl reload apache2
🌐 Acceso web
Abre tu navegador y entra a:

arduino
Copy code
http://<tu_IP>/glpi
Usuario inicial: glpi

Contraseña: glpi

🧠 Prueba de flujo de tickets
Crea usuarios:

normal (usuario estándar)

tech (técnico)

Inicia sesión con normal → Crea un nuevo ticket

Inicia sesión con tech → Asigna, resuelve y agrega la solución

Regresa a normal → Cierra el ticket

Estados del ticket:
Nuevo → En curso → Resuelto → Cerrado

💾 Respaldo con rsync
Script ejemplo:

bash
Copy code
#!/bin/bash
rsync -avz /var/www/html/glpi /home/backups/glpi-$(date +%F)
Para automatizarlo:

bash
Copy code
sudo crontab -e
0 2 * * * /usr/local/bin/backup-glpi.sh
