pipeline {
    agent any

    stages {
        // Parar los servicios que ya existen o en todo caso hacer caso omiso
        stage('Parando los servicios...') {
            steps {
                bat '''
                    docker compose -p demo down || exit /b 0
                '''
            }
        }

        // Eliminar las imágenes creadas por ese proyecto
        stage('Eliminando imágenes anteriores...') {
            steps {
                bat '''
                    for /f "tokens=*" %%i in ('docker images --filter "label=com.docker.compose.project=demo" -q') do (
                        docker rmi -f %%i
                    )
                    if errorlevel 1 (
                        echo No hay imagenes por eliminar
                    ) else (
                        echo Imagenes eliminadas correctamente
                    )
                '''
            }
        }

        // Del recurso SCM configurado en el job, jala el repo
        stage('Obteniendo actualización...') {
            steps {
                checkout scm
            }
        }

        // Construir y levantar los servicios
        stage('Construyendo y desplegando servicios...') {
            steps {
                bat '''
                    docker compose up --build -d
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado con éxito'
        }

        failure {
            echo 'Hubo un error al ejecutar el pipeline'
        }

        always {
            echo 'Pipeline finalizado'
        }
    }
}

/*pipeline{
    agent any

    environment {
        // Definir variables de entorno si es necesario
        PATH = '/usr/local/bin:/:${env.PATH}'
    }

    stages {
        /// Etapa para detener los servicios
        stage('Parando los servicios'){
            steps{
                sh '''
                docker compose -p demo down || true 
                '''
            }
        }

        //Etapa para eliminar las imágenes viejas
        stage('Eliminando las imágenes anteriores'){
            steps{
                sh '''
                IMAGES=$(doker images --filter "label=com.docker.compose.project=demo" -q)
                if [ -n "$IMAGES" ]; then
                    docker rmi -f $IMAGES
                else
                    echo "No hay imágenes para eliminar."
                fi
                '''
            }
        }
        //Etapa para bajar la actualización del repo
        stage ('Bajando la actualización del repo'){
            steps{
                checkout scm
            }
        }

        //Etapa para construir y desplegar
        stage('Construyendo y desplegando'){
            steps{
                sh '''
                docker compose up --build -d
                '''
            }
        }

        //Post actions
        post {
            success {
                echo 'Pipeline completado con éxito.'
            }
            failure {
                echo 'Ocurrió un error durante la ejecución del pipeline.'
            }
            always {
                echo 'Ejecución del pipeline finalizada.'
            }
        }
    }
}*/