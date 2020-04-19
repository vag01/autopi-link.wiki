Welcome to the autopi-link wiki!
## Purpose of autopi-link:
The autopi-link transfers the necessary telemetry data from your car to ABRP (A Better Route Planner) so you can live monitor your vehicle on the ABRP web interface or mobile app.

## Here is how to setup the autopi-link
* In the AutoPi web interface, go to **Advanced** and then to **Custom Code**
* Click on **Create**
* In **Name**, set: **my_abrp_iternio** (this is just a name that I used, you may use something else, but it must start by "my_")
* In **Description** you may enter a short text that explains what the code does (for instance: ABRP telemetry data transmission)
* In **Type**, choose **Execution**
* The **Enabled** field must be checked
* Replace what is in the **Code** text area by the code copied from https://github.com/iternio/autopi-link/blob/master/my_abrp.py
* Click on **Create** to save the cuctom code record

After this you must go in **Jobs** (in **AutoPi** -> **Advanced** -> **Jobs**).
* Click on **Create**
* Complete the new Job record like explained hereafter (replace with your specific settings):
* * **Name**: my_abrp
* * **Description**: this is an optional description for you to remember what that cron job does
* * **Enabled**: Checked
* * **Run on start**: Checked
* * **Max running**: 1
* * **Cron Helper**: Every 1 minute
* * **Function**: my_abrp_iternio.tlm (this is the name that we gave previously to that custom code record, with ".tlm" at the end)
* **Arguments**:
* * **Metadata**: leave empty
* * **Args**: leave empty
* * **Kwargs**: 
* * * token="--_put-your-abrp-token-here_--" (this is a code that you obtain from ABRP when you register your account)
* * * car_model="hyundai:kona:19:64:other" (this depends on your car model, this example is for a Hyundai Kona 64kW of 2019)
* * **Returner**: Cloud

After that click on **Save** and then on **Sync** to synchronize your changes with the AutoPi (this may take some time, as your AutoPi dongle must be on-line in order to complete.

Once done your should be starting receiving telemetry data from your car in your ABRP mobile application of web interface - assuming that you have logged in here with the account to which belongs the **token** that you entered here above.
