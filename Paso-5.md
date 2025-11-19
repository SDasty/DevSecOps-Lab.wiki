# 5: Configuración de SonarQube
## 5.1 Acceder a SonarQube

Abre el navegador: http://localhost:9000
Credenciales por defecto:

Usuario: admin
Contraseña: admin


Cambia la contraseña cuando lo solicite

## 5.2 Configurar token de acceso

Ve a My Account → Security → Generate Tokens
Nombre: devsecops-token
Tipo: Global Analysis Token
Guarda el token generado

## 5.3 Crear proyecto en SonarQube

Click en Create Project → Manually
Project key: devsecops-project
Display name: DevSecOps Project
Click Set Up

## 5.4 Instalar SonarScanner
# Descargar SonarScanner
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.8.0.2856-linux.zip

# Descomprimir
unzip sonar-scanner-cli-4.8.0.2856-linux.zip

# Mover a directorio apropiado
sudo mv sonar-scanner-cli-4.8.0.2856-linux /opt/sonar-scanner

# Agregar al PATH
echo 'export PATH=$PATH:/opt/sonar-scanner/bin' >> ~/.bashrc
source ~/.bashrc

## 5.5 Ejecutar análisis de SonarQube
# Desde el directorio del proyecto
sonar-scanner \
  -Dsonar.projectKey=devsecops-project \
  -Dsonar.sources=app/src \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=TU_TOKEN_AQUI