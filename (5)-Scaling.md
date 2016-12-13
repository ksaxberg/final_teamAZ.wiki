#Benchmarking
**Masking**:

* The initial gdalwarp runtime depends on the system it runs on, on a small machine timing was over an hour as it processed 16Gb of spatial data

* The actual masking of a query collection of lat/lon points has a negligible runtime. 


**Data Collection**: 

* It took one worker approx. 1.5 minutes to download climate data for both scenarios for one coordinate

* With 2 workers it took 7 hours for Arizona (~450 coordinates)

* With 3 workers this took 11 hours for Florida (~1400 coordinates)


**MoLS**:

* Download is related to data transfer from Github

* Each model run has a variable runtime

* For the full range of ~150 years, expected runtime was between 1 to 2 hours

* Matlab seems not to be able to run differently at once, meaning that regardless of configuration of workers on an instance, expected runs per hour was between .8 to 1.4 

* When the 44 vcpu nodes and 4 vcpu nodes are performing the same, there is clearly a severe bottleneck. 
RAM requirements above 2GB


**Visualization**:

* Assuming you have QGIS already installed, the visualization approach we took in this project should take around 12 hours to create 2 videos (RCP 4.5 and RCP 8.5) visualizing mosquito abundance over any state of interest


#Scaling Details

**Data collection**:
 
* For downloading the daily climate data by latitude/longitude point, you are limited by the maximum load the NKN server can tolerate, thus limiting the degree to which you can distribute tasks

* Generating a Makeflow file and using Workqueue with just a few workers was used for this data collection approach.

* If the request for data fails because the server is overloaded, the python script will try sending the request again 


**Containers**:

* Using a container with both Matlab R2016b and CC-tools. 
-Allows for a consistent computing environment: hub.docker.com/r/ksax/matlab-cctools


**MoLS/Chameleon**:

* As a distributed task for workers, the MoLS github repo is cloned and modified as necessary to use in another python script. 

* Depending on resources available, start workers in a container on each instance to process the data.


**Routes for Reconfiguration**:

* Without modifying the model, Amazon has a container service which would allow for 1000 containers to run the model. This would appear to address the current limitation, where seemingly the only way to improve the run completion time is to increase the number of instances. The quality of the instance running each container may not matter, meaning the very cheap end of Amazon’s virtual machine selection is available. Using 1000 instances this way would cost somewhere in the neighborhood of $50-$100 an hour.

* In modifying the model, adding the multithreading capabilities of Matlab into the model run may allow multiple core machines to drastically improve runtime. Moving the model away from Matlab could also drastically improve efficiency and scalability.
