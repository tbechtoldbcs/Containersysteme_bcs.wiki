Datei erstellen und mit Editor öffnen  
vi Dockerfile  


`# Baut auf bereits vorhandenes File auf  
FROM ubuntu  
# Verwalter  
MAINTAINER tobias.bechtold@smail.inf.h-brs.de  

RUN apt-get update
CMD ["echo", "Image erstellt"]`
