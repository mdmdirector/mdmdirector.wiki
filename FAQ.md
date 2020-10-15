Questions / FAQ 

* Can MDMDirector be used without MicroMDM
  * **No** the following relies on a valid and fully configured MicroMDM server to talk to.
* Does MDMDirector manage profiles it does not know about? 
  * **No** MDMDirector cannot take action on profiles it does know about therefore it's safe to deploy without it removing existing profiles deployed
* Can MDMDirector manage existing profiles ?  
  * **Yes** It can however these must be imported again into MDMDirector
* Can MDMDirector apply profiles based on serial
  * **Yes** The rest api supports applying based on serial
* Can MDMDirector apply profiles / InstallApplications to all devices?
  * **Yes** The rest api supports the `*` wildcard in place of a serial number or UDID
* Does MDMDirector make it easier to use MicroMDM
  * **Maybe** You definitely still need to understand what MicroMDM is doing under the hood

