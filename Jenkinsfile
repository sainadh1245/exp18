node {
    stage('Checkout') {
        git branch: 'main',
            url: 'https://github.com/sainadh1245/exp18.git'
    }

    stage('Build') {
        sh 'javac Main.java'
    }

    stage('Test') {
        sh 'java Main'
    }

    stage('Deploy') {
        echo 'Application Deployed Successfully'
    }
}
