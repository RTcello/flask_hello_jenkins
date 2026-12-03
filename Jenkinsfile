pipeline {
    agent {
        kubernetes {
            // this label will be the prefix of the generated pod's name
            label 'jenkins-agent-my-app-v4'
            // le pod est detruit des la fin du build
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
      image: docker:dind
      command:
        - cat
      tty: true
      securityContext:
        privileged: true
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
                    sh "dockerd --insecure-registry=registry.jenkins.svc.cluster.local:5000 > /tmp/dockerd.log 2>&1 &"
                    sh "sleep 10"
                    sh "docker build -t registry.jenkins.svc.cluster.local:5000/pythontest:latest ."
                    sh "docker push registry.jenkins.svc.cluster.local:5000/pythontest:latest"
                }
            }
        }
    }
}
