## Configure maven in MAC

`
 export M2_HOME=/usr/local/apache-maven/apache-maven-3.3.9

 export M2=$M2_HOME/bin

 export PATH=$M2:$PATH
`

Now, open **.bash_profile** through vim editor and paste the above configuration 

`vim ~/.bash_profile`

To save the **.bash_profile**, press **ESC key** and type **:x** and then **ENTER key**.

## Java setup

update the below in your **.bash_profile**. Make sure you have JDK version 1.8 installed in your machine

`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_65.jdk/Contents/Home`