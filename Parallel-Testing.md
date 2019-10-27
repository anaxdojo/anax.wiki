Since anax provides a spring boot application parallel testing can be done by starting two spring boot applications with diff parameter of suite name at the same time.

For having to run two suites in parallel: suiteA, suiteB you can achieve it by CI tool- Jenkins pipelines, as:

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