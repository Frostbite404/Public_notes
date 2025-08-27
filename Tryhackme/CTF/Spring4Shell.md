Date : 24 Jun 2024

==CVE-2010-1622==
Also known as [[Log4j]]
# How does it work
-> To understand Spring4Shell, it is important that we understand CVE-2010-1622. Spring MVC (Model-View-Controller) is part of the Spring Framework which makes it easy to develop web applications following the MVC design pattern. One of the features of Spring MVC is that it automatically instantiates and populates an object of a specified class when a request is made based on the parameters sent to the endpoint. In simple terms, this could be abused to overwrite important attributes of the parent class, resulting in remote code execution. 


-> Spring4Shell works along similar lines, bypassing the mitigation that were added to patch CVE-2010-1622. The majority of the exploits for the Spring4Shell vulnerability operate by forcing the application to write a malicious ==.jsp== file (effectively plain-text Java which Tomcat can execute — much like a PHP web-server would execute files with a ==.php ==extension) to the web-server. This web-shell can then be executed to gain remote command execution over the target.

# Limitations 

-> The Spring4Shell vulnerability affects Spring Core before version 5.2, as well as in versions 5.3.0-17 and 5.2.0-19, running on a version of the Java Development Kit (JDK) greater than or equal to 9. The publicly available exploits currently available only work on applications deployed to Apache Tomcat as WARs; however, the Spring Framework maintainers have stated that they believe there may be other ways to exploit the vulnerability.