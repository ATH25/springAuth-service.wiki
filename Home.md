# How to test Auth Service?  
Go to   
_http://localhost:9191/app/oauth/token_ in postman (you can use other tools as well)    
Change the request type to POST.    

**In the header tab add the following key value pairs**   
Content-Type: application/x-www-form-urlencoded    
Authorization: Basic aHRtbDU6cGFzc3dvcmQ=    

**In the Authorization tab change the type to _Basic Auth_ and add the following values for Username and Password:**    
Username: html5   
Password: secret   

**Go to body tab and select _x-www-form-urlencoded_**       
Enter the following key value pairs      
username: name1     
password: password1    
grant_type: password    
scope: openid     
client_id: html5         [optional]            
client_secret: password         [optional]         










