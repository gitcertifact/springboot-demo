pipeline{
    agent any
    tools {
        jdk 'JDK21'  // 👈 debe coincidir con el nombre que configuraste en Manage Jenkins > Tools
        maven 'M3'   // usa el Maven que configuraste en Global Tools
    }
    environment {

        // Variables del proyecto
        SONARQUBE_ENV = 'Sonarqube'
        APP_NAME = 'limits-service'
        DOCKER_IMAGE = "microfact/${APP_NAME}"
        DOCKER_TAG = "${env.BUILD_NUMBER}"
        SONAR_PROJECT_KEY = 'limits-service'
    }

    stages{
        stage('Init') {
            steps {
                echo "✅ Inicio de pipeline para ${APP_NAME}"
                sh 'echo "JAVA_HOME=$JAVA_HOME"'
                sh 'mvn -version'   // 👈 confirma en el log qué JDK está usando Maven realmente
            }
        }
        stage('Checkout'){
            steps{
                // Clona el repositorio y la rama que seleccionaste en el job
                checkout scm
                echo "📦 Código clonado desde: ${env.GIT_URL}"
            }
        }

        stage('Build & Test') {
            steps {
                echo "🔨 Compilando ${APP_NAME}..."
                // Como usas Maven (por el pom.xml)
                sh 'mvn clean compile'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo "📦 Empaquetando JAR..."
                sh 'mvn package -DskipTests'  // Skip tests para acelerar (ya se corrieron)
            }
        }
        stage('SonarQube analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_ENV}") {
                    sh """
                        mvn sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT_KEY}
                    """
                }
            }
        }/*
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }*/
        stage('Build Docker Image') {
             steps {
                 script {
                     // Construye la imagen usando el Dockerfile en la raíz
                     sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                     // También etiqueta como latest
                     sh "docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest"
                 }
             }
         }

        stage('Deploy Container') {
            steps {
                script {
                    // Detener y eliminar contenedor anterior si existe
                    sh "docker stop ${APP_NAME} || true"
                    sh "docker rm ${APP_NAME} || true"

                    // Ejecutar nuevo contenedor
                    sh """
                        docker run -d \
                            --name ${APP_NAME} \
                            --restart unless-stopped \
                            --network microservices-net \
                            -p 9001:9001 \
                            ${DOCKER_IMAGE}:${DOCKER_TAG}
                    """
                    echo "✅ Contenedor ${APP_NAME} desplegado en puerto 9001"
                }
            }
        }
    }
    post{
        success{
            echo "🎉 Pipeline completado exitosamente para ${APP_NAME}"
        }
        failure{
            echo "❌ Pipeline falló para ${APP_NAME}"
        }
        always {
            // Limpiar espacio en disco
            sh 'docker system prune -f'
        }

    }
}