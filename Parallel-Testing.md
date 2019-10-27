Since anax provides a spring boot application parallel testing can be done by starting two spring boot applications with different suite name at the same time.

Having to run two suites in parallel: suiteA, suiteB you can achieve it via Jenkins pipelines, as:

      stage('Run suite  - parallel'){
        steps{
          script{
            try{
              parallel(
                Browser_1:{
                  try{
                     sh 'java -jar  -Danax.exec.suite=suiteA path_to_jar/*SNAPSHOT.jar'
                  }catch(err){sh 'exit 1'}
                },
                Browser_2:{
                  try{
                     sh 'java -jar -Danax.keepResults=true -Danax.exec.suite=suiteB path_to_jar/*SNAPSHOT.jar'
                  }catch(err){sh 'exit 1'}
                })
             }catch(err){}
           }
        }
      }

      post {
          always {
             allure includeProperties: false, jdk: '', results: [[path: 'allure-results']]
         }
     }

**-Danax.keepResults=true** : parameter that point to anax **NOT** to delete the allure report files on each suite finish, so as the results of both suites will be included on finally the exported allure results