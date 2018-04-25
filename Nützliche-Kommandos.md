Container im Hintergrund laufen lassen:  
docker run -d “Container”   
  
Alle laufenden Container stoppen:  
docker container stop $(docker ps -q)   
  
Alle Container löschen:  
docker rm $(docker ps -a -q)   
  
Bevor ein Image gelöscht werden kann, müssen alle erstellten Container zum Image gelöscht werden:  
docker container stop $(docker ps --filter "name=Image_Name")  
docker rm $(docker ps --filter "name=Image_Name")  
docker image rm Image_Name  

