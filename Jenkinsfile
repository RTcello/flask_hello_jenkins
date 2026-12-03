pipeline {
    agent {
        kubernetes {
            // this label will be the prefix of the generated pod's name
            label 'jenkins-agent-my-app-v5'
            // le pod est conserve 10 min : le cache du demon docker evite de
            // retélécharger l'image de base a chaque build
            idleMinutes 10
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
    - name: kubectl
      image: lachlanevenson/k8s-kubectl:v1.17.2
      command:
        - cat
      tty: true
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
                    sh "dockerd --insecure-registry=10.96.44.223:5000 --dns 8.8.8.8 --dns 1.1.1.1 > /tmp/dockerd.log 2>&1 &"
                    sh "sleep 10"
                    sh "docker build -t 10.96.44.223:5000/pythontest:latest ."
                    sh "docker push 10.96.44.223:5000/pythontest:latest"
                }
            }
        }

        stage('Deploy') {
            steps {
                container('kubectl') {
                    sh 'kubectl --server=https://kubernetes.default.svc --token=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token) --certificate-authority=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt apply -f kubernetes/deployment.yaml'
                    sh 'kubectl --server=https://kubernetes.default.svc --token=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token) --certificate-authority=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt apply -f kubernetes/service.yaml'
                    sh 'kubectl --server=https://kubernetes.default.svc --token=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token) --certificate-authority=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt rollout restart deployment/pythontest'
                }
            }
        }
    }
}
