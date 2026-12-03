pipeline {
    agent {
        kubernetes {
            // this label will be the prefix of the generated pod's name
            label 'jenkins-agent-my-app'
            // le pod est detruit des la fin du build
            idleMinutes 0

            // Conteneur qui execute les tests python (image du Dockerfile)
            containerTemplate {
                name 'python'
                image 'python:3.7'
                command 'cat'
                ttyEnabled true
            }

            // Conteneur qui construit et pousse l'image Docker
            containerTemplate {
                name 'docker'
                image 'docker'
                command 'cat'
                ttyEnabled true
            }

            // Acces au demon Docker de la machine
            hostPathVolume(hostPath: '/var/run/docker.sock', mountPath: '/var/run/docker.sock')
        }
    }

    stages {
        stage('Test python') {
            steps {
                container('python') {
                    sh "pip install -r requirements.txt"
                    sh "python test.py"
                }
            }
        }

        stage('Build image') {
            steps {
                container('docker') {
                    sh "docker build -t localhost:4000/pythontest:latest ."
                    sh "docker push localhost:4000/pythontest:latest"
                }
            }
        }
    }
}
