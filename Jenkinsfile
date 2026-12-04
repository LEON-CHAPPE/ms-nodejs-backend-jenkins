pipeline {
    agent {
        docker {
            image 'devops-agent:latest'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }

    environment {
        APELLIDO         = "leon"
        ACR_NAME         = "acrglobalcicd"
        ACR_LOGIN_SERVER = "${ACR_NAME}.azurecr.io"
        IMAGE_NAME       = "my-nodejs-app-${APELLIDO}"
        RESOURCE_GROUP   = "rg-cicd-terraform-app-araujobm"
        AKS_NAME         = "aks-dev-eastus"
    }

    stages {

        // ==========================================
        // INTEGRACIÓN CONTINUA (CI)
        // ==========================================

        stage('[CI] Instalar dependencias de app') {
            steps {
                sh '''
                  echo ">>> Instalando dependencias con npm..."
                  npm install
                '''
            }
        }

        stage('[CI] Ejecutar pruebas unitarias') {
            steps {
                sh '''
                  echo ">>> Ejecutando pruebas unitarias..."
                  npm run test:unit
                '''
            }
        }

        stage('[CI] Ejecutar pruebas de integración') {
            steps {
                sh '''
                  echo ">>> Ejecutando pruebas de integración..."
                  npm run test:integration
                '''
            }
        }

        stage('[CI] Azure Login') {
            steps {
                withCredentials([
                    string(credentialsId: 'azure-clientId',       variable: 'AZ_CLIENT_ID'),
                    string(credentialsId: 'azure-clientSecret',   variable: 'AZ_CLIENT_SECRET'),
                    string(credentialsId: 'azure-tenantId',       variable: 'AZ_TENANT_ID'),
                    string(credentialsId: 'azure-subscriptionId', variable: 'AZ_SUBSCRIPTION_ID')
                ]) {
                    sh '''
                      echo ">>> Iniciando sesión en Azure..."
                      az login --service-principal \
                        --username="$AZ_CLIENT_ID" \
                        --password="$AZ_CLIENT_SECRET" \
                        --tenant="$AZ_TENANT_ID"

                      az account set --subscription "$AZ_SUBSCRIPTION_ID"
                    '''
                }
            }
        }

        stage('[CI] AKS Credentials') {
            steps {
                sh '''
                  echo ">>> Obteniendo credenciales de AKS..."
                  az aks get-credentials \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --overwrite-existing
                '''
            }
        }

        stage('[CI] Generar ID corto del commit') {
            steps {
                script {
                    env.IMAGE_TAG = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    echo ">>> IMAGE_TAG generado: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('[CI] Build and Push Docker Image') {
            steps {
                sh '''
                  echo ">>> Login al ACR..."
                  az acr login --name $ACR_NAME

                  echo ">>> Construyendo imagen Docker..."
                  docker build -t $ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG .

                  echo ">>> Subiendo imagen al ACR..."
                  docker push $ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        // ==========================================
        // DESPLIEGUE CONTINUO - DEV (CD-DEV)
        // ==========================================

        stage('[CD-DEV] Deploy a AKS') {
            steps {
                script {
                    env.ENV = "dev"
                    env.API_PROVIDER_URL = "https://dev.api.com"
                }
                sh '''
                  echo ">>> Renderizando manifiesto k8s-dev.yml..."
                  envsubst < k8s.yml > k8s-dev.yml
                  cat k8s-dev.yml

                  echo ">>> Desplegando en AKS (DEV)..."
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-dev.yml" \
                    --file k8s-dev.yml
                '''
            }
        }

        stage('[CD-DEV] Imprimir IP del servicio') {
            steps {
                script {
                    obtenerIpLoadBalancer("my-nodejs-service-${env.APELLIDO}-dev")
                }
            }
        }

        // ==========================================
        // DESPLIEGUE CONTINUO - QA (CD-QA)
        // ==========================================

        stage('Aprobación QA') {
            steps {
                input message: '¿Aprobar despliegue hacia el ambiente de QA?', ok: 'Desplegar a QA'
            }
        }

        stage('[CD-QA] Deploy a AKS') {
            steps {
                script {
                    env.ENV = "qa"
                    env.API_PROVIDER_URL = "https://qa.api.com"
                }
                sh '''
                  echo ">>> Renderizando manifiesto k8s-qa.yml..."
                  envsubst < k8s.yml > k8s-qa.yml
                  cat k8s-qa.yml

                  echo ">>> Desplegando en AKS (QA)..."
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-qa.yml" \
                    --file k8s-qa.yml
                '''
            }
        }

        stage('[CD-QA] Imprimir IP del servicio') {
            steps {
                script {
                    obtenerIpLoadBalancer("my-nodejs-service-${env.APELLIDO}-qa")
                }
            }
        }

        // ==========================================
        // DESPLIEGUE CONTINUO - PRD (CD-PRD)
        // ==========================================

        stage('Aprobación PRD') {
            steps {
                input message: '¿Aprobar despliegue hacia el ambiente de PRODUCCIÓN (PRD)?', ok: 'Desplegar a PRD'
            }
        }

        stage('[CD-PRD] Deploy a AKS') {
            steps {
                script {
                    env.ENV = "prd"
                    env.API_PROVIDER_URL = "https://prd.api.com"
                }
                sh '''
                  echo ">>> Renderizando manifiesto k8s-prd.yml..."
                  envsubst < k8s.yml > k8s-prd.yml
                  cat k8s-prd.yml

                  echo ">>> Desplegando en AKS (PRD)..."
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-prd.yml" \
                    --file k8s-prd.yml
                '''
            }
        }

        stage('[CD-PRD] Imprimir IP del servicio') {
            steps {
                script {
                    obtenerIpLoadBalancer("my-nodejs-service-${env.APELLIDO}-prd")
                }
            }
        }
    }
}

// ==========================================
// FUNCIÓN AUXILIAR PARA OBTENER LA IP
// ==========================================
def obtenerIpLoadBalancer(String serviceName) {
    sh """
      echo ">>> Intentando obtener IP del LoadBalancer para ${serviceName}..."
      LB_IP=""
      MAX_RETRIES=10
      RETRY_COUNT=0

      while [ -z "\$LB_IP" ] && [ \$RETRY_COUNT -lt \$MAX_RETRIES ]; do
        LB_IP=\$(kubectl get svc ${serviceName} -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
        if [ -z "\$LB_IP" ]; then
          RETRY_COUNT=\$((RETRY_COUNT+1))
          echo "Intento \$RETRY_COUNT/\$MAX_RETRIES: IP aún no asignada, esperando 10s..."
          sleep 10
        fi
      done

      if [ -z "\$LB_IP" ]; then
        echo ">>> ERROR: No se pudo obtener la IP del LoadBalancer después de \$MAX_RETRIES intentos."
        exit 1
      else
        echo ">>> IP del LoadBalancer asignada para ${serviceName}: \$LB_IP"
      fi
    """
}
