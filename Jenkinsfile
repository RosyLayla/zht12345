pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 10, unit: 'MINUTES')
    }

    // 如果 Jenkins 已在“全局工具配置”中配置 JDK 和 Maven，
    // 可取消下面注释，并把名称改成自己配置的名称。
    // tools {
    //     jdk 'JDK17'
    //     maven 'Maven3.9'
    // }

    stages {
        stage('检出代码') {
            steps {
                checkout scm
            }
        }

        stage('编译项目') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('执行 JUnit 测试') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/TEST-*.xml',
                          allowEmptyResults: true
                }
            }
        }
    }
}
