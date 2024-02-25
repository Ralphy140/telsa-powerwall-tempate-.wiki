
The overall flow that you need to follow with all the steps highlighted below are, create 2 sensors from the one that you get in the powerwall config. this makes it so that when the battery is charging and discharging you are getting a positive value for your sensor( required for the way the system in the energy dashboard works) then you are taking all the point states of whats and turning them into kWh thats a complete sum to see all the energy flowing in and out from today. 



1)  Identify the name that the Battery Power is given, in my case it is sensor.my_home_battery-power i suspect that yours will be the same 

![Screenshot 2024-02-25 at 5 08 03 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/57cde643-19e5-450f-b892-0d60f32ca83b)

![Screenshot 2024-02-25 at 5 08 16 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/f32eed84-0132-4da4-90e7-f089aacc4822)


2) You are going to need to create 2 template sensors, this can be found in devices & Sevices and then click on helper then new helper. You will want to select "Template Sensor"
![Screenshot 2024-02-25 at 5 27 56 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/d9c30281-4cf5-45d8-8afa-f303068f3d69)

3) Create a Tempate sensor called powerwall_discharge_watts with the following state tempate code making sure the sensor name is corrrect if it is you should see a value show up in preview 

![Screenshot 2024-02-25 at 5 14 59 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/2b579a44-b76e-4c55-8914-d47746953400)


```

          {% set export_power = states('sensor.my_home_battery_power') | float  %}
          {% if export_power > 0 %}
          {{ ( export_power ) | round (2) }}
          {% else %}
          {{ 0 }}
          {% endif %}

```
3) Do the same as above but with the new name called powerwall_charge_watts with the following state template code making sure the sensor name is corrrect if it is you should see a value show up in preview 


```

          {% set import_power = states('sensor.my_home_battery_power') | float  %}
          {% if import_power < 0 %}
          {{ ( (import_power * -1) ) | round (2) }}
          {% else %}
          {{ 0 }}
          {% endif %}
```


4) create an Intergration - Riemann sum intergral sensor with the powerwall_discharge_watts as the sourse sensor this will be called "Powerwall_export" 
![Screenshot 2024-02-25 at 5 16 20 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/c9ecb68a-8e80-462b-9531-1ec5273a6d2e)
5) create an Intergration - Riemann sum intergral sensor with the powerwall_charge_watts as the sourse sensor this will be called "Powerwall_import" 



6) Go to your eneryg dashbaord config and add the 2 new sensors as the battery, energy going to the battery is "import" and enrgy coming out of the battery is "export" 

![Screenshot 2024-02-25 at 5 34 14 pm](https://github.com/Ralphy140/telsa-powerwall-tempate-/assets/85327073/0232ac8a-12af-4360-9dd4-e0df40122dd7)

you should now see battery details in energy dashboard, the cool thing about all of this work is that there is a bug that messes all the stats up if you charge or export to the grid (like what you do with amber )  
