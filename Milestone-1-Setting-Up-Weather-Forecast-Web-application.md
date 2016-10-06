# Team Members:

Janak Bhalla <br>
Manikandan Murugesan <br>
Raghuveer Raavi <br>
Sruthi Ramesh Vani <br>

# Instructions to launch and test the micro service:
1. We have made separate branches for our micro services. Therefore, a dummy commit to these branches will build Travis CI and trigger Amazon CodeDeploy and run the code on EC-2.
2. Our micro services are already running on the amazon ec-2 instance and the corresponding IP-address is http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com/
3. If you want to re-deploy the services again, please make dummy commits on the branch. If you want to re deploy on new EC-2 Instances, update the .travis.yml files accordingly.
4. You can find our forked repo here: https://github.com/rraavi/TeamBash

# Testing:
* UI: UI is deployed on http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:9001/login/

        Login credentials for the UI are: 
	        Username : admin
	        Password : 123456

* Data Ingestor: http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:65000/getUrl/give-your-valid-parameters-here/
       1. This micro service will always generate a valid URL, given the correct parameters from the UI.
* Storm Detection: http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:34000/getKml/noaa-nexrad-level2.s3.amazonaws.com/1996/06/06/KVBX/KVBX19960606_001958.gz
       1. This module will give either the dummy kml whenever there is enough data to characterize a storm 
       2. It returns nothing, whenever there is no enough data to detect storm. The selection is completely random.
* Storm Clustering: Do a post request containing the kml data on  http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:7777/StormClustering/
* Forecast Trigger: Do a post method on  http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:8100/api/forecastTrigger
* Run Weather forecast service: Do a get method on http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:8200/runweatherforecast 
* Registry: Registry micro service will be logging the events onto the RDS in the background silently. You can view logs by selecting logStats. 


# Note:
Our UI might breakdown sometimes, that doesn’t mean the other micro services are down. So whenever the UI is down and you want to check the validity of other microservices use  http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:8888/dataIngestor/3/1996/06/06/KVBX/ for testing. 
Here with this url we are assuming that the UI is sending us the correct parameters to dataIngestor through API Gateway. API Gateway is essentially now sending this URL to dataIngestor and then to Storm detection and all other micro services. Meanwhile in the background our registry will be logging the events.
Possible scenarios with the output are as follows:
*	**Case 1:** When run weather forecast doesn’t forecast any storms, then the output will be something like “Good news! There are no storms predicted, Are we running today?”
*	**Case 2:** If it forecasts any storms it will output a kml data file containing Radar info with Hail and so on.
*	**Case 3:** Forecast Trigger microservice randomly decides whether or not to run the forecast. If it decides not to run the forecast, it will return a flag false and displays on the browser.
*	**Case 4:** Storm detection module will return a dummy kml , whenever there is enough data to characterize a storm, otherwise it would return an empty message with 206 HTTP status code, which looks something like “{"code":206,"message":"http://localhost:34000/getKml/noaa-nexrad-level2.s3.amazonaws.com/1996/06/06/KABR/KABR19960606_000202.gz"}”.

Lastly to check if the registry micro service is effectively logging all the events, Open Terminal and type in the following:
* mysql --host=teambash.cfofssvi9hbo.us-west-2.rds.amazonaws.com --port=3306 --user=admin --password=password TeamBash
* SHOW TABLES; (To display log, microservices and users tables)
* Run select query on the Log to display the logs. Users to display the users and their passwords who have access to the login.


If the UI, doesn’t break down, you would notice the output rendered on a html page instead of displaying it raw as described in the cases above.


