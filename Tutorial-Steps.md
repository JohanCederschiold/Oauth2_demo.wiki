## [First commit with basic oauth2 authorization](https://github.com/JohanCederschiold/Oauth2_demo/commit/2e35d67e522d1d1ed45e7234efe23b842d7309ea)

I created a basic project with the web-dependency. I also added the jquery, bootstrap and webjars-locator-core dependencies for the appearance of the static webpage that is added under RESOURCES/STATIC.  

Additionally I added spring-boot-starter-oauth2-client after registering my app with github. The client ID and secret will replace the dummyvalues that I run in a local application.yml.  
Please note that final part of the url _needs to match the registration Id_ in application.yml which in this case is "**github**" (line 6).

## [Adding link for login with github](https://github.com/JohanCederschiold/Oauth2_demo/commit/d1000bba06695cbb784a72df997a621777909f09)  
We are creating a simple controller that returns the name. We also add logic to the webpage that determines what to display. We need to define antmatchers to allow entry to the webpage without authorization (since the content changes on login).  

## [Adding a button and logic for logging out](https://github.com/JohanCederschiold/Oauth2_demo/commit/17ef7cfb66f4949aa3753cc390d6c552bc00bf80)  
In this section we are adding the possibility to log out. 
Spring has built-in support for a '/logout'-endpoint that will perform the necessary steps (clear cookies etc). Where are doing some configuration related to cookie handling that might not be required (or handles differently) with a higher level JS-framework.   

## [Add google as an Oauth2 alternative](https://github.com/JohanCederschiold/Oauth2_demo/commit/4a2bab1998f9f767d7315ff8a2a94cb55eee8bde)  
Here we add google as a second alternative for logging in. You need to register an app with google to get the necessary credentials.  
Please note that final part of the url _needs to match the registration Id_ in application.yml which in this case is "**google**" (line x).