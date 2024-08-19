For at luge de værste børnesygdomme ud af <https://github.com/rimi-itk/dpl_pretix>, lægger vi for med en test på vores egen server så vi har fuld adgang til at nulstille og kontrolle testomgivelserne. Vi har også vores egen [pretix](https://pretix.eu/)-installation på samme server og har således også fuld kontrol over pretix og kan rydde op efter testen.

# DPL-CMS

På <https://dpl-cms.srvitkhulk.itkdev.dk/> kan man logge ind som følgende brugere (adgangskoder udleveres ved personlig henvendelse til en ansvarlig programmør eller projektleder hos ITK Development):

* administrator       
* authenticated       
* editor              
* external_system     
* local_administrator 
* mediator            
* patron              

Brugernavnet afspejler den rolle som brugeren har.

## pretix for DPL CMS

Modulet der opretter og vedligeholder events i pretix, “pretix for DPL CMS” (dpl_pretix), findes på <https://www.drupal.org/project/dpl_pretix/> og kan [installeres i DPL-CMS](https://dpl-cms.srvitkhulk.itkdev.dk/admin/modules/install). Vælg en [“alpha”-release](https://www.drupal.org/project/dpl_pretix/releases?version=10.0.0-alpha) og _ikke_ “10.x”. Fejlrettelser vil blive lavet i nye alpha-releases indtil vi er nået hen til noget vi tør kalde en “beta”-release – eller måske endda _første release_.

Når dpl_pretix er installeret, kan man på [/admin/config/dpl_pretix](https://dpl-cms.srvitkhulk.itkdev.dk/admin/config/dpl_pretix) lave indstillinger for hvordan data udveksles med pretix.

På <https://dpl-cms.srvitkhulk.itkdev.dk/admin/modules/update> kan man tjekke for nye opdateringer af dpl_pretix (tryk på “Check manually” for at hente nye opdateringer).

## Fejlrapportering

Eventuelle fejl og mangler i dpl_cms rapportes på <https://github.com/rimi-itk/dpl_pretix/issues>.

# pretix

Vores pretix-testinstallation findes på <https://pretix.dpl-cms.srvitkhulk.itkdev.dk/> og man kan logge ind med brugernavnet dpl-cms@localhost (adgangskode udleveres ved personlig henvendelse til en ansvarlig programmør eller projektleder hos ITK Development).


