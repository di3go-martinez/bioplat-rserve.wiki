Rserve corre como un container Docker. Con lo que se puede interactuar mediante los comandos y mecanismos standard provistos por Docker:

- docker ps 

  lista los containers que están corriendo y puertos que tiene asignados

- docker logs -f \<continer-id\>
  
  Ver el log actual de Tomcat

- http-r-server/logs/
  - tomcat-logs
  
    Logs históricos del tomcat

- http-r-server/webapps/R4JServer 
  
  Deployment del servidor R