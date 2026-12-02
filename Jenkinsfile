// pipeline {
//     agent any

//     environment {
//         REGISTRY = "localhost:5000"
//         IMAGE_NAME = "abh-app"
//     }

//     stages {
//         stage('1. Checkout Code') {
//             steps {
//                 checkout scm
//             }
//         }

//         stage('2. Application Build & Test') {
//             steps {
//                 bat 'C:\Users\Vilesh\AppData\Local\Programs\Python\Python313\python.exe'
//             }
//         }

//         stage('3. Build & Tag Docker Image') {
//             steps {
//                 bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
//             }
//         }

//         stage('4. Push Image to Registry') {
//             steps {
//                 bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
//                 bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
//             }
//         }
//     }

//     post {
//         success {
//             echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
//         }
//     }
// }

pipeline {
    agent any

    // environment {
    //     REGISTRY = "localhost:5000"
    //     IMAGE_NAME = "abh-app"
    // }
    environment {
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "abh-app"
    DOCKER = "C:\\Users\\Vilesh\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
}

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Users\\Vilesh\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        // stage('3. Build & Tag Docker Image') {
        //     steps {
        //         bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
        //     }
        // }
        stage('3. Build & Tag Docker Image') {
    steps {
        bat '"%DOCKER%" --version'
        bat '"%DOCKER%" build -t localhost:5000/abh-app:%BUILD_NUMBER% -t localhost:5000/abh-app:latest .'
    }
}

    //     stage('4. Push Image to Registry') {
    //         steps {
    //             bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
    //             bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
    //         }
    //     }
    // }
        stage('4. Push Image to Registry') {
    steps {
        bat '"%DOCKER%" push localhost:5000/abh-app:%BUILD_NUMBER%'
        bat '"%DOCKER%" push localhost:5000/abh-app:latest'
    }
}

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }

        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
