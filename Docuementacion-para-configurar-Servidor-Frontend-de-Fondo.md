# Manual: Configuración de Sitio Web con Proxy Nginx

## Servidor de Frontend Interno

### Script de Inicio
```bash
#!/bin/bash
# Actualización e instalación
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt install nginx -y && sudo systemctl start nginx && sudo systemctl enable nginx
timedatectl set-timezone America/Bogota

# Limpiar configuración inicial
sudo rm /etc/nginx/sites-enabled/default
sudo rm /usr/share/nginx/html/*
sudo systemctl restart nginx

# Levantar sitio web
sudo mkdir -p /var/www/misitio/html
sudo chown -R $USER:$USER /var/www/misitio
sudo chmod -R 755 /var/www

# Crear archivo index
sudo sh -c 'echo "<h1>¡Bienvenido desde $(hostname)!</h1>" > /var/www/misitio/html/index.html'

# Configuración del sitio
sudo tee /etc/nginx/sites-available/misitio <<EOF
server {
    listen 80;
    server_name _;
    root /var/www/misitio/html;
    index index.html;

    location / {
        try_files \$uri \$uri/ =404;
    }
    
    # Bloquear acceso a archivos ocultos
    location ~ /\\. {
        deny all;
    }

    # Deshabilitar logs si no son necesarios
    access_log off;
    error_log /var/log/nginx/misitio-error.log;
}
EOF

# Habilitar sitio
sudo ln -s /etc/nginx/sites-available/misitio /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl restart nginx

# Verificación
curl -I http://localhost