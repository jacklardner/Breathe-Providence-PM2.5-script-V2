# Breathe-Providence-PM2.5-script-V2

This is the version 2 Breathe Providence PM2.5 script. The goal of this script
is to download PM2.5 readings from the Breathe Providence air sensor network and
apply a baseline and hygroscopic correction to enhance the accuracy of the
readings. This correction was developed the Berekeley BEACO2N group and this
script is developed based on a similar R script internal to Breathe Providence.

The raw inputs to the model include reference PM2.5 data contained in the 
"cleaned pm2.5 data" folder, and all other inputs are downloaded via the BEACO2N
API. It should be noted that this script can only produce data in the date range
that is available in the "cleaned pm2.5 data/Sensor01 PM reference.csv" file 
(which is currently from 2022 until late 2026). Once new reference PM2.5 data
from the Myron J. Francis AQS supersite is available, that can then be added to
the end of that CSV and the script can then correct more BEACO2N data.
Unfortunately, that data from the AQS API can take months to upload to the AQS
backend, though I would recommend waiting for that processed data to be
available for use in this script (rather than using pre-processed data provided
directly by DEM). I will do my best to update the reference data in this script
once it becomes available (though it will not gain a new script or data version
number). The output of this script is a CSV of corrected PM2.5 values in a wide
format. It is placed in a folder called "corrected sets".

The code can be run quite simply by running all the code blocks in order in the
"new pm25.ipynb" notebook after defining the start_date, start_time, end_date,
and end_time parameters. The runtime can be quite long due to large downloads
of minutely data for 25 sensors, and downloading chunks of data to ensure the
API doesn't fail. Downloading data from the full 2022-2026 range took 2 hours on
my machine. I would recommend having at least 5gb of free space on your machine
to run this code. Necessary packages include pandas, numpy, and scipy.optimize.

See the attached writeup for more details. Please contact john_lardner@brown.edu
for any questions or concerns.