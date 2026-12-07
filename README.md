# Kite power flight data acquired on 30 March 2017

## Introduction
The two datasets were recorded during two separate test flights on 30 March 2017 at the former airfield Valkenburg, close to Leiden, the Netherlands. This was just six days after the [maiden flight](https://github.com/awegroup/Flightdata24032017) of a newly developed sensor rig for in situ measurement of the relative flow velocity. Next to the measured data, the kite was video recorded in-flight from a GoPro camera mounted on the suspended kite control unit (KCU).

For this particular test flight, the kite power system was equipped with a Leading Edge Inflatable (LEI) V3 kite with a total wing surface area of 25 m² and a projected area of 19.76 m². The mass of the wing was 11 kg, the mass of the suspended kite control unit (KCU) was 8.4 kg, the mass of the IMU and GPS sensors mounted on the center strut of the wing was 2.4 kg and the mass of the sensor rig for relative flow measurements was 1.0 kg. The traction force was transferred to the ground station by a tether made of Dyneema with a diameter of 4 mm and a line density of 0.013 kg/m. The ground station with 20 kW nominal traction power was used. More details of the configuration of the kite subsystems for this test and the use of the data for aerodynamic characterization of the kite are given in [[2](#Oehler2018b)]. A general description of the kite power system is given in [[3](#Vlugt2013)].

The first flight lasted from 11:31 until 12:03, when both the weak link and the safety line broke. For this first flight, the ground station was placed on the concrete platform of [site 5](media/2017-01-23_Test_sites_Valkenburg.pdf).

![V3 kite](media/breaking_weak_link.jpg)  
*Recoiling tether just after the breaking of the weak link (first_14:24:10.ts).*


This test flight was captured on video from the ground and a video camera mounted on the KCU.
![V3 kite](media/crosswind_flight.jpg)  
*Video still of the wing from the KCU's onboard camera, just before diving into a right turn. Crosshair added during [video postprocessing](makevideo.sh) (launch_kcu_14:06:21.ts).*

Due to a changing wind direction, the ground station was relocated to the center of the airfield, [site 6](media/2017-01-23_Test_sites_Valkenburg.pdf). The second flight lasted from 16:26 until 16:39, when it ended by a backstall landing of the kite.

## Content of the data set

The acquired data is provided in csv-format. 

- [First flight](DA_2017-03-30_FL01_11-30-29_12-03-06.csv)
- [Second flight](DA_2017-03-30_FL02_16-24-41_16-40-33.csv)

In the content description we use the following abbreviations:
- KCU: Kite control unit, sometimes denoted also as control pod
- GS: Ground station
- NED: North-East-Down reference frame

<!--- descriptions and units reconstructed from ProcessData's Log.py --->

Variables `airspeed_*` were not populated during these flight tests.

| ID | Variable      | Description   | Unit          |
| ----- | ------------- | ------------- |------------- |
|  0 |  `time` | time relative to launch | s |
|  1 | `date` | date | dd-mm-yyyy |
|  2 | `time_of_day` | time  | hh:mm:ss |
|  3 | `airspeed_temperature` | air temperature | °C |
|  4 | `airspeed_diff_pressure_filtered` | Pitot differential pressure  | Pa |
|  5 | `airspeed_diff_pressure_raw` | Pitot differential pressure raw | Pa |
|  6 | `airspeed_pressure` | barometric pressure | Pa |
|  7 | `airspeed_voltage_1` | voltage for sideslip angle | V |
|  8 | `airspeed_voltage_2` | voltage for vertical inflow angle | V |
|  9 | `airspeed_voltage_ref` | reference voltage | V |
| 10 | `lat_xsens` | Xsens latitude | deg |
| 11 | `long_xsens` | Xsens longitude | deg |
| 12 | `alt_xsens` | Xsens altitude | m |
| 13 | `lat_pixhawk` | Pixhawk latitude | deg |
| 14 | `long_pixhawk` | Pixhawk longitude | deg |
| 15 | `alt_pixhawk` | Pixhawk altitude | m |
| 16 | `phi_xsens` | Xsens roll | deg/s |
| 17 | `theta_xsens` | Xsens pitch | deg/s |
| 18 | `psi_xsens` | Xsens yaw | deg/s |
| 19 | `phi_pixhawk` | Pixhawk roll | deg/s |
| 20 | `theta_pixhawk` | Pixhawk pitch | deg/s |
| 21 | `psi_pixhawk` | Pixhawk yaw | deg/s |
| 22 | `d_phi` | Xsens delta azimuth angle | deg |
| 23 | `d_theta` | Xsens delta polar angle | deg  |
| 24 | `d_psi` | Xsens delta course angle | deg |
| 25 | `vx` | x(north)-velocity Xsens | m/s |
| 26 | `vy` | y(east)-velocity Xsens | m/s |
| 27 | `vz` | z(down)-velocity Xsens | m/s |
| 28 | `acc_x` | x(north)-acceleration Xsens | m/s² |
| 29 | `acc_y` | y(east)-acceleration Xsens | m/s² |
| 30 | `acc_z` | z(down)-acceleration Xsens | m/s² |
| 31 | `u_av_batt` | average voltage KCU battery (last 50 ms) | V  |
| 32 | `u_min_depower` | min. battery voltage depower motor controller (last 50 ms) | V |
| 33 | `u_min_steering` | min. battery voltage steering motor controller (last 50 ms) | V |
| 34 | `podstate_counter` | sequence number of the KCU state message | - |
| 35 | `wind_dir` | wind direction at GS, 0 at north, clockwise positive | deg |
| 36 | `wind_vel` | wind speed at ground station | m/s |
| 37 | `gnd_lat` | GS latitude | deg |
| 38 | `gnd_long` | GS longitude | deg |
| 39 | `gnd_alt` | GS altitude | m |
| 40 | `v_reelout` | tether reeling velocity | m/s |
| 41 | `tether_length` | tether length | m |
| 42 | `force` | tether force | N |
| 43 | `u_batt` | GS main battery voltage | V |
| 44 | `est_upwind_direction` | average upwind direction (last 300 s) at 6 m height | rad |
| 45 | `est_wind_velocity` | average wind velocity (last 300 s) at 6 m height | m/s |
| 46 | `est_app_wind_kite` | estimated relative flow velocity at kite | m/s |
| 47 | `pos_east` | position of kite relative to GS | m |
| 48 | `pos_north` | position of kite relative to GS | m |
| 49 | `height` | estimated height of kite above GS | m |
| 50 | `elevation` | elevation angle | rad |
| 51 | `azimuth` | azimuth angle, 0 straight downwind, positive to right | rad |
| 52 | `kite_distance` | radial distance swivel head to furthest point on kite | m |
| 53 | `heading` | heading angle | deg |
| 54 | `course` | course angle | deg |
| 55 | `est_tether_length_reelout`  | length of deployed tether (reference point: swivel) |  m |
| 56 | `rel_steering` | relative steering input | % |
| 57 | `rel_depower` | relative depower input | % |  
| 58 | `set_steering` | set value of the steering | - |
| 59 | `set_depower` | set value of the depower | - |

# References

<a name="Oehler2019">[1]</a> Johannes Oehler, Roland Schmehl: "Aerodynamic characterization of a soft kite by in situ flow measurement". Wind Energy Science, vol. 4, no. 1, pp. 1-21, 2018. [https://doi.org/10.5194/wes-4-1-2019](https://doi.org/10.5194/wes-4-1-2019)

<a name="Vlugt2013">[2]</a> Rolf van der Vlugt, Johannes Peschel, Roland Schmehl: "Design and Experimental Characterization of a Pumping Kite Power System". In: Uwe Ahrens, Moritz Diehl, Roland Schmehl (eds.) Airborne Wind Energy. Green Energy and Technology, chap. 23, pp. 403-425, Springer, Berlin Heidelberg, 2013. [https://doi.org/10.1007/978-3-642-39965-7_23](https://doi.org/10.1007/978-3-642-39965-7_23)

<a name="Roullier2020">[3]</a> Arthur Roullier: "Experimental analysis of a kite system's dynamics". MSc Thesis, EPFL, 2020. [https://doi.org/10.5281/zenodo.7752407](https://doi.org/10.5281/zenodo.7752407)

<a name="Salma2020">[4]</a> Volkan Salma, Felix Friedl, Roland Schmehl: "Improving reliability and safety of airborne wind energy systems". Wind Energy, vol. 23, no. 2, pp. 340-356, 2020. [https://doi.org/10.1002/we.2433](https://doi.org/10.1002/we.2433)

<a name="Schelbergen2024a">[5]</a> Mark Schelbergen, Roland Schmehl: "Swinging motion of a kite with suspended control unit". Wind Energy Science, vol. 9, no. 6, pp. 1323-1344, 2024. [https://doi.org/10.5194/wes-9-1323-2024](https://doi.org/10.5194/wes-9-1323-2024)

<a name="Schelbergen2024b">[6]</a> Mark Schelbergen: "Power to the airborne wind energy performance model: Estimating long-term energy production with an emphasis on pumping flexible-kite systems". PhD Thesis, Delft University of Technology, 2024. [https://doi.org/10.4233/uuid:353d390a-9b79-44f1-9847-136a6b880e12](https://doi.org/10.4233/uuid:353d390a-9b79-44f1-9847-136a6b880e12)

## Author

Roland Schmehl (email: r.schmehl@tudelft.nl)

Faculty of Aerospace Engineering, Delft University of Technology, Kluyverweg 1, 2629 HS Delft, The Netherlands

## License

This data set is licensed under the [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Acknowledgements

The authors are grateful to Bert Buchholz, Johannes Peschel, Pietro Faggiani, Joep Breuer and Marius Hörle for operating the system during the test flight.