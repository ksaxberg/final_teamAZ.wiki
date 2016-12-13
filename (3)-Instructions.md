##Dependencies:


##Instructions for Code Use:

1. Clone the github repo

2. Create compute environment (Chameleon)

     (1) Create an instance (note minimum specs for Matlab, Docker, etc) team used CC-Ubuntu16.04 for the image.

     (2) Install Docker and configure configure SSH public key information 

     (3) Take snapshot of instance

     (4) From “Images” section, find your snapshot and “Launch Instance”

     (5) Name instance (when launching multiple images [i.e. for worker nodes], numbers will be appended to the instance name)

     (6) Under “Instance Count” chose the number of images

     (7) Verify the correct “Instance Snapshot” is selected

     (8) Complete “Access & Security” tab, select the primary key used when setting up your instance
     
     (9) Launch

3. Download the National Landcover Database 2011 Data

4. Use gdalwarp to convert the projection system to your query coordinate system

5. Choose your state of interest and retrieve the list of latitude/longitude coordinates from DataCollection/IDs.

6. Run maskData.py to select the 30% developed land areas

7. Execute createMakeflow.py, if you want to distribute the collection of data with Makeflow. To just download a single point of data, execute MakeRequests.py with the latitude and longitude coordinates as arguments. Three CSV files (historical and two future models) are downloaded per coordinate point (latitude/longitude).  This collects historical data from 1950 and future climate model predictions to 2099, both RCP 4.5 and RCP 8.5. The files are placed within the same folder as the existing CSV files.

8. When you have collected the data for all points of interest, execute mergeCSVs.py to combine the historical and future files to run through the MoLS.
Run this data through the model in a highly distributed fashion to produce mosquito abundance estimates. Use makeMakeflow.py, GetMoLS.sh, and Run_Model.py to do this across however many workers and instances, as infrastructure limits allow. 

9. Initialize Makeflow workqueue 

         nohup makeflow -T wq -N TeamAZ_AZ45 Makeflow.makeflow -p 1024 > make.stdout 2> make.stderr < /dev/null & 

10. To speed up the process, on master node install and configure Ansible & Ansible host file with IP information of worker nodes.

11. Start Workers
     (1) If using Ansible, refer to work_queue.yml for an example Ansible file and use the command 

         ansible-playbook work_queue.yml. 
     (2)The command to spin up docker on a worker without Ansible: 

         docker run --net="host" ksax/matlab-cctools /bin/bash -c "work_queue_worker -N TeamAZ_AZ85 -N TeamAZ_FL45"
 
(TeamAZ_AZ45 and TeamAZ_FL45 refer to different project queues, several steps back, we initialized TeamAZ_AZ45)
 
12. Execute VizFormat.py to concatenate all csv outputs of the MoLS into a single CSV with all data. This file can be put into PostGIS and small subsets of the data can be imported into a GIS tool (ArcGIS, QGIS, etc.) as map layers.

13. Using MonthlyAvg.py, monthly averages are calculated for mosquito abundance (or any desired climate variable) for visualization. 

14. Create PNG Images for Video

    (1) Import the CSV output of MonthlyAvg.py as a delimited text layer in QGIS desktop

    (2) Update the properties of the point data

       -Change the marker to be “graduated”

       -Change the marker to be a square of size 4km x 4km (.04 degrees wide)

       -Choose the color scheme and classify the range of values that take on which color in the color ramp

       -Change the transparency of the layer if desired

       -Use the time manager to export PNG images

       -Add the point data layer to the TimeManager

       -Specify preferences on the displayed time stamp

       -Export the images as frames to the directory of your choice

15. Use FFmpeg to stitch together the images (https://ffmpeg.org/) or another comparable tool.

     (1) Go to the directory that holds all of the frames

     (2) Run ffmpeg, specifying framerate and naming scheme

          ffmpeg -framerate 5 -i frame%05d.png -b:v 10M -r ntsc -crf 10 AZ_rcp45.mpg -y


###For more detailed code documentation:
[Data Collection Documentation](https://github.com/ksaxberg/final_teamAZ/blob/master/DataCollection/DataCollection_Documentation)

[Data Analysis Documentation](https://github.com/ksaxberg/final_teamAZ/blob/master/ScaleUp/ScaleUp_Documentation.txt)

[Data Visualization Documentation](https://github.com/ksaxberg/final_teamAZ/blob/master/Visualization/Visualization_Documentation.txt)