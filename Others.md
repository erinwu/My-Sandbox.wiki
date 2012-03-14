**SSH**

    nano ~/.ssh/config
    host www.coursepark.com coursepark.com
    ForwardAgent yes
    User david
    host staging.coursepark.com dev.coursepark.com autoqa.coursepark.com sandbox.coursepark.com
    User david
    ForwardAgent yes
   
    (save and now at command line, and then in the VM)
    nano ~/.ssh/known_hosts (remove all text)    
    
    ssh staging.coursepark.com
    (enter key and then password)




**Naming:**

    variables with names such as $LNUsers -> would be $lnUsers: variables start with lower case always
    a class it would be like LnUser
    New words get capital