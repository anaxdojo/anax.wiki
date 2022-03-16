`java -jar -Dspring.profiles.active=<Profile> -Danax.keepResults=true -Danax.exec.suite=<Suite_Name> <YOUR_PROJECT>target/<YOUR_PROJECT>*.jar
`


Options:

-**Dspring.profiles.active** : provide spring active profile (in case there is any)

-**Danax.keepResults** = true : keeps results during parallel suite execution

-**Danax.exec.suite** = <suite_name> to run

