pipeline {
    agent {
        kubernetes {
            // this label will be the prefix of the generated pod's name
            label 'jenkins-agent-my-app'
            // le pod est detruit des la fin du build : evite la reutilisation
            // d'un pod cree avec un ancien modele
            idleMinutes 0
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    component: ci
spec:
  containers:
    - name: python
      image: python:3.7
      command:
        - cat
      tty: true
    - name: docker
      image: docker
      command:
        - cat
      tty: true
      volumeMounts:
        - mountPath: /var/run/docker.sock
          name: docker-sock
  volumes:
    - name: docker-sock
      hostPath:
        path: /var/run/docker.sock
"""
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
                    sh "docker build -t localhost:4000/pythontest ."
                    sh "docker push localhost:4000/pythontest"
                }
            }
        }
    }
}
