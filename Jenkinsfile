pipeline {
    agent any

    environment {
        SERVER_IP = '3.107.156.130'
        MYSQL_ROOT_PASSWORD = credentials('db-root-password')
        MYSQL_PASSWORD = credentials('db-app-password')
        SPRING_DATASOURCE_PASSWORD = credentials('db-app-password')
    }

    stages {
        stage('checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Aditya8688/3tierapp.git'
            }
        }
        stage('package backend') {
            steps {
                dir('backend') { sh 'mvn clean package' }
            }
        }
        stage('package frontend') {
            steps {
                dir('frontend') { sh 'npm install && npm pack' }
            }
        }
        stage('build images') {
            steps {
                sh '''
                    docker build -t dbimg ./database/
                    docker build -t backimg ./backend/
                    docker build -t frontimg:v1.0 ./frontend/
                '''
            }
        }
        stage('network') {
            steps {
                sh 'docker network inspect appnet || docker network create appnet'
            }
        }
        stage('run database') {
            steps {
                sh '''
                    docker rm -f dbcont || true
                    docker run -d --name dbcont --network appnet \
                      --restart unless-stopped \
                      -v dbdata:/var/lib/mysql \
                      -e MYSQL_ROOT_PASSWORD \
                      -e MYSQL_DATABASE=threetierdb \
                      -e MYSQL_USER=appuser \
                      -e MYSQL_PASSWORD \
                      dbimg
                '''
            }
        }
        stage('wait for database') {
            steps {
                sh '''
                    for i in $(seq 1 60); do
                      docker exec dbcont mysqladmin ping -h 127.0.0.1 --silent && exit 0
                      sleep 2
                    done
                    docker logs dbcont
                    exit 1
                '''
            }
        }
        stage('run backend') {
            steps {
                sh '''
                    docker rm -f backcont || true
                    docker run -d --name backcont --network appnet \
                      --restart unless-stopped \
                      -p 8888:8080 \
                      -e SPRING_DATASOURCE_URL="jdbc:mysql://dbcont:3306/threetierdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
                      -e SPRING_DATASOURCE_USERNAME=appuser \
                      -e SPRING_DATASOURCE_PASSWORD \
                      -e APP_CORS_ORIGIN="http://$SERVER_IP:8989" \
                      backimg
                '''
            }
        }
        stage('run frontend') {
            steps {
                sh '''
                    docker rm -f frontcont || true
                    docker run -itd --name frontcont --network appnet \
                      -p 8989:3000 \
                      -e REACT_APP_API_URL="http://$SERVER_IP:8888/api/users" \
                      frontimg:v1.0
                '''
            }
        }
    }
}
