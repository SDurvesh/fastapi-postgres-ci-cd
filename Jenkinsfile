pipeline {
  agent any

  environment {
    IMAGE_NAME = "fastapi-postgres-app"
    IMAGE_TAG  = "${env.BUILD_ID}"
    FULL_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"

    APP_CONTAINER = "fastapi-app"
    DB_CONTAINER  = "pg-db"
    DOCKER_NETWORK = "backend"

    POSTGRES_USER     = "appuser"
    POSTGRES_PASSWORD = "apppass"
    POSTGRES_DB       = "appdb"
    POSTGRES_PORT     = "5432"
    POSTGRES_HOST     = "${DB_CONTAINER}"
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh '''
          docker build -t ${FULL_IMAGE} .
        '''
      }
    }

    stage('Prepare Network & DB') {
      steps {
        sh '''
          if ! docker network ls --format '{{.Name}}' | grep -q "^${DOCKER_NETWORK}$"; then
            docker network create ${DOCKER_NETWORK}
          fi

          if ! docker ps -a --format '{{.Names}}' | grep -q "^${DB_CONTAINER}$"; then
            docker run -d \
              --name ${DB_CONTAINER} \
              --network ${DOCKER_NETWORK} \
              -e POSTGRES_USER=${POSTGRES_USER} \
              -e POSTGRES_PASSWORD=${POSTGRES_PASSWORD} \
              -e POSTGRES_DB=${POSTGRES_DB} \
              -v /opt/postgres-data:/var/lib/postgresql/data \
              -p ${POSTGRES_PORT}:5432 \
              postgres:16
          else
            docker start ${DB_CONTAINER}
          fi
        '''
      }
    }

    stage('Deploy Application') {
      steps {
        sh '''
          if docker ps --format '{{.Names}}' | grep -q "^${APP_CONTAINER}$"; then
            docker stop ${APP_CONTAINER}
            docker rm ${APP_CONTAINER}
          fi

          docker run -d \
            --name ${APP_CONTAINER} \
            --network ${DOCKER_NETWORK} \
            -e POSTGRES_USER=${POSTGRES_USER} \
            -e POSTGRES_PASSWORD=${POSTGRES_PASSWORD} \
            -e POSTGRES_DB=${POSTGRES_DB} \
            -e POSTGRES_HOST=${POSTGRES_HOST} \
            -e POSTGRES_PORT=${POSTGRES_PORT} \
            -p 8000:8000 \
            ${FULL_IMAGE}
        '''
      }
    }

    stage('Health Check') {
      steps {
        sh '''
          echo "Checking Health..."
          sleep 5
          curl -s http://fastapi-app:8000/health || exit 1
        '''
      }
    }
  }

  post {
    success {
      echo "Deployment Successful!"
    }
    failure {
      echo "Deployment Failed — Check Logs"
    }
  }
}

