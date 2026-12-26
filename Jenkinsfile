pipeline {
    agent any
    tools {
        // O nome deve ser EXATAMENTE o mesmo cadastrado nas Ferramentas
        jdk 'JDK_17'
    }
    stages {
        stage('build backend'){
            steps {
                bat 'mvn clean package -DskipTests=true'
            }
        }
        stage(' Junit Testes'){
            steps {
                bat 'mvn test'
            }
        }
          stage('Sonar analysis'){
              environment{
                  scannerHome = tool 'sonar_scanner'
              }
              steps {
                    withSonarQubeEnv('sonar_local'){
                        withEnv(['SONAR_SCANNER_OPTS=--add-opens=java.base/java.lang=ALL-UNNAMED']) {
                            script {
                                bat "${scannerHome}/bin/sonar-scanner -e -Dsonar.projectKey=deployback -Dsonar.host.url=http://localhost:9000 -Dsonar.login=849e9cadd301bd28751e2fe723a2e145851c01bb -Dsonar.java.binaries=target"
                            }
                        }
                    }
            }
        }
        stage("Quality gate"){
            steps{
                sleep(40)
                timeout(time:1, unit: 'MINUTES'){
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage("Deploy BackEnd"){
            steps{
               deploy adapters: [tomcat8(alternativeDeploymentContext: '', credentialsId: 'Tomcatlogin', path: '', url: 'http://localhost:8001/')], contextPath: 'tasks-backend', war: 'target/tasks-backend.war'
            }
        }
        stage("Api teste"){
            steps{
                dir('BackEndt test'){
                    git branch: 'devops', url: 'https://github.com/luizsfl/tasks-api-test.git'
                    bat 'mvn test'
                }
            }
        }
        
        stage("Deploy FrontEnd"){
            steps{
                dir('FrontEnd'){
                    git branch: 'devops', url: 'https://github.com/luizsfl/tasks-frontend.git'
                    bat 'mvn clean package'
                    deploy adapters: [tomcat8(alternativeDeploymentContext: '', credentialsId: 'Tomcatlogin', path: '', url: 'http://localhost:8001/')], contextPath: 'tasks', war: 'target\\tasks.war'
                }   
            }
        }

        stage("FrontEnd Testes"){
            steps{
                dir('FrontEnd teste'){
                    git branch: 'devops', url: 'https://github.com/luizsfl/tasks-functional-tests.git'
                    bat 'mvn test'
                }
            }
        }

    }
}

