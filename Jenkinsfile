// Jenkinsfile — Freelancer-App · Entregas 2 y 3 (Integración Continua)
// Flujo: commit -> GitHub -> Jenkins (Poll SCM) -> Checkout -> Build -> Test
// Entrega 3: etiqueta las imágenes también con el SHA del commit (igual que CircleCI)
// y archiva el resultado de la prueba como artefacto del build.
//
// Credenciales que deben existir en Jenkins (Manage Jenkins > Credentials):
//   freelancer-mongo       Username with password  -> MONGO_USER / MONGO_PASSWORD
//   freelancer-jwt-secret  Secret text             -> JWT_SECRET
// Ningún secreto vive en este archivo ni en el repositorio.

pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()          // el compose usa nombres fijos: un build a la vez
    timeout(time: 20, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  triggers {
    // Jenkins corre en localhost y GitHub no puede llegar a un webhook,
    // así que Jenkins consulta el repositorio cada ~2 minutos.
    pollSCM('H/2 * * * *')
  }

  environment {
    // Valores NO secretos
    MONGO_DB      = 'freelancerdb'
    BACKEND_PORT  = '5000'
    FRONTEND_URL  = 'http://localhost:3000'
    // Desde el contenedor de Jenkins, "localhost" es Jenkins mismo;
    // el puerto publicado del backend se alcanza por host.docker.internal
    API_URL       = 'http://host.docker.internal:5000'
    APP_VERSION   = '1.2.0'           // versión de la aplicación (CHANGELOG.md / etiqueta v1.2.0)
    IMAGE_BACKEND = 'freelancer-app-backend'
    IMAGE_MONGO   = 'freelancer-app-mongo'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'git log -1 --pretty="Commit %h | %an | %s"'
        script {
          env.GIT_SHORT = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
        }
      }
    }

    stage('Build') {
      steps {
        // El .env se arma desde las credenciales guardadas en Jenkins.
        // Jenkins enmascara los valores (****) en la consola.
        withCredentials([
          usernamePassword(credentialsId: 'freelancer-mongo',
                           usernameVariable: 'MONGO_USER',
                           passwordVariable: 'MONGO_PASSWORD'),
          string(credentialsId: 'freelancer-jwt-secret', variable: 'JWT_SECRET')
        ]) {
          sh '''
            umask 077
            {
              echo "MONGO_USER=$MONGO_USER"
              echo "MONGO_PASSWORD=$MONGO_PASSWORD"
              echo "MONGO_DB=$MONGO_DB"
              echo "JWT_SECRET=$JWT_SECRET"
              echo "BACKEND_PORT=$BACKEND_PORT"
              echo "FRONTEND_URL=$FRONTEND_URL"
            } > .env
          '''
        }
        sh 'docker version --format "Docker cliente {{.Client.Version}} / motor {{.Server.Version}}"'
        sh 'docker compose config --quiet'          // valida el compose antes de construir
        sh 'docker compose build'                   // construye los dos servicios: backend y mongo
        // Tres etiquetas por imagen: versión (del compose), número de build y SHA del commit
        sh 'docker tag ${IMAGE_BACKEND}:${APP_VERSION} ${IMAGE_BACKEND}:build-${BUILD_NUMBER}'
        sh 'docker tag ${IMAGE_BACKEND}:${APP_VERSION} ${IMAGE_BACKEND}:sha-${GIT_SHORT}'
        sh 'docker tag ${IMAGE_MONGO}:${APP_VERSION} ${IMAGE_MONGO}:build-${BUILD_NUMBER}'
        sh 'docker tag ${IMAGE_MONGO}:${APP_VERSION} ${IMAGE_MONGO}:sha-${GIT_SHORT}'
        sh 'docker image ls --filter reference=${IMAGE_BACKEND} --filter reference=${IMAGE_MONGO}'
      }
    }

    stage('Test') {
      steps {
        sh 'docker compose down -v --remove-orphans || true'     // parte de cero
        // --wait falla si mongo o backend no llegan a "healthy"
        sh 'docker compose up -d --wait --wait-timeout 120'
        sh 'docker compose ps'
        // DNS de "mongo" desde backend, health, escritura, lectura y verificación en mongo.
        // Si cualquier paso falla, el script sale con error y el build queda en FAILURE.
        // pipefail: si la prueba falla, el tee no oculta el error
        sh 'mkdir -p resultados && bash -o pipefail -c "bash scripts/prueba-comunicacion.sh | tee resultados/prueba-comunicacion.log"'
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'resultados/*.log', allowEmptyArchive: true
    }
    success {
      echo "Build #${env.BUILD_NUMBER} OK (v${env.APP_VERSION}, commit ${env.GIT_SHORT}): imágenes construidas y comunicación backend <-> mongo verificada."
    }
    fixed {
      echo "Build #${env.BUILD_NUMBER} corrige el fallo del build anterior."
    }
    failure {
      echo "Build #${env.BUILD_NUMBER} FALLÓ. Logs de los contenedores:"
      sh 'docker compose ps -a || true'
      sh 'docker compose logs --no-color --tail=80 || true'
    }
    cleanup {
      // Se ejecuta siempre, al final: apaga el stack y borra el .env con secretos
      sh 'docker compose down -v --remove-orphans || true'
      sh 'rm -f .env'
    }
  }
}
