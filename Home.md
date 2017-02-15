## Working with Primo

New UI in production (use this to test myAccount functionality):
 
http://onesearch.library.northeastern.edu/primo-explore/search?vid=NU

New UI in staging (as of Feb. 15):
 
http://northeastern-primostaging.hosted.exlibrisgroup.com/primo-explore/search?vid=NUdev&sortby=rank&lang=en_US

Clean view, old UI (or swap in vid=NU_CLEAN to the URL's above)
http://onesearch.library.northeastern.edu/primo_library/libweb/action/search.do?vid=NU_CLEAN

#### Other useful links

Configuring the new UI using the backoffice (Ex libris knowledgebase)
http://knowledge.exlibrisgroup.com/Primo/Product_Documentation/New_Primo_Interface/Back_Office_Configuration_for_New_UI

Sandboxing the frontend from Primo's Backend
https://github.com/NEU-Libraries/scholar-onesearch/wiki/Sandboxing-the-frontend-from-Primo's-Backend


#### List of libraries with new Primo UI implemented

* Boston University
http://buprimo.hosted.exlibrisgroup.com/primo-explore/search?institution=BOSU&vid=BU
* Carleton College
https://apps.carleton.edu/campus/library/
* St. Olaf College
http://www.stolaf.edu/library
* California State University San Marcos
https://biblio.csusm.edu/
* Colorado School of Mines
http://library.mines.edu/
* Tennessee Technological University
https://www.tntech.edu/library
* Buckinghamshire New University
http://bucks.ac.uk/home_eu_students/library
* Cambridge University
http://www.lib.cam.ac.uk/
* Edinburgh Napier University
http://my.napier.ac.uk/library/Pages/Library.aspx
* University of Surrey
http://www.surrey.ac.uk/library/
* Sussex University
http://www.sussex.ac.uk/library
*Tarrant County College
https://primo-pmtna01.hosted.exlibrisgroup.com/primo-explore/search?institution=TCCDALMA&vid=TCCD2017
* University of East London
https://www.uel.ac.uk/Discover/Library



#### Rules

* Check for duplicate issues first.
  * If there is a duplicate issue, add a comment to that.
* Don't assign me issues, I will take care of assigning it to the right people.
* Apply labels:
  * Critical Importance
     * Unable to use.
  * Medium Importance
     * Difficult to use. Looks really bad and doesn't look like the rest of the design.  
  * Low Importance
     * Worth fixing, but not going to block a user from using the product.
  * etc. don't be afraid to add new labels, but look at which ones already make sense.

#### Markdown template

Copy and paste this into the issue body. Note you can add the screenshot by dragging, pasting or uploading the image into the body.
- - -

     * Screenshot: ![screnshot](http://ge.tt/api/1/files/51erV3i/0/blob?download)
     * URL: http://www.example.com
     * Browser: Chrome 27 on Mac
     * Description: I was trying to use the facets on the page



#### Turns into.
- - -


* Screenshot: ![screnshot](http://ge.tt/api/1/files/51erV3i/0/blob?download)
* URL: http://www.example.com
* Browser: Chrome 27 on Mac
* Description: I was trying to use the facets on the page

- - -
#### How to get these:

* [Hot to take a screenshot](http://www.take-a-screenshot.org/)
* [Find my browser information through javascript](http://www.quirksmode.org/js/detect.html)