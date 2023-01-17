# Datalogging a WRX

## Abstract
This project aims to compare both the performance increase and health effects of different modifications on a car. The data recorded while driving the car is input into our program, and graphs of the performance and health are the output. These graphs will give a clear indication to which modification provided the best increase in speed. Also, the graphs will help ensure that none of the modification are harmful to the car or engine. This report goes over inspiration for the project, problems that it aimed to solve, the implementation and code of the program, graphs that were produced, and conclusions that were drawn from the output.
Note: We recommend reading through the glossary of terms first to familiarize yourself with any terms that are do not understand.

## Introduction
### Motivation
Car enthusiasts are always looking for ways to push their cars to the limits, but often the only way to measure any change in power is by “feeling” the acceleration while driving. This can only be so accurate because it relies on the driver’s personal observations. They can try and record their speed, but this is not only dangerous to do while driving, but also requires compiling all the videos and counting frame by frame to see changes in speed. Another option is to take the car to get a “Dyno” which is when you put the car on a big machine that measures the power output. This is very accurate, however will usually cost over $500.
Another problem that car enthusiasts run into is measuring the health of their engine. Since they are pushing the car to its limits, it is often crucial to keep track of what is happening in the engine to make sure nothing goes wrong. Also, when modifying parts of the engine, they want to make sure they do not break another part of it.  
### Goal
The goal of this project will be to determine which modification will provide the
best increase of speed for a 2002-2005 Subaru WRX, while ensuring the car stays
within ideal ranges for a number of specifications.
### Scope
This project will run multiple tests on each of the following modifications:
* Intake cleaning (seafoam)
* Weight reduction in Car
* 91 vs 93 octane (higher quality fuel)
* Ignition Timing (delayed vs advanced)
* Lightweight pulley (reduces weight on spinning engine component and thus reduces necessary force to start/run engine)

Each modification will be added to the car, and at least 5 test runs will be made
after installation. The test run will consist of a Wide Open Throttle “pull” (full
acceleration) in third gear from the same spot on the road. An “Accessport” will be
plugged into the car’s OBD2 port to monitor multiple parameters listed below. This will
give us enough data to determine which is the best.
This project will monitor each of the following parameters:
 
* A/F Learning
* A/F ratio
* Boost
* Calculated Load
* Comm Fuel Final
* DAM
* Feedback Knock
* Fine Knock Learn
* Ignition Timing
* Intake Temp
* MAF, MAF Volts
* RPM
* TD Boost Error
* Throttle Position
* Vehicle Speed
* Wastegate Duty 

## Problem definitions
**Record speed of car**: We need to find a way to accurately measure the speed of the car and save the data. This is important because just “feeling” the speed of the car is not accurate enough to compare speed changes.

**Record health of car**: We need to find a way to accurately measure the parameters listed earlier so that we can ensure that none of the modifications are harming the car or engine in any way.

**Download data**: We need to download the speed and health data that we recorded so that we can use it in our program. 
Wrangle speed data: We need to filter the data so that we can isolate pulls. This is important because we need to gauge pulls to compare the speed increase of the car

**Wrangle health data**: We need to process the health data and compare it to ideal ranges. This is so we can see if the car is healthy.

**Graph Speed data**: We need to graph our wrangled data to make it easy to see which modification affect the speed the most

**Graph Health Data**: We need to graph the health data vs the ideal ranges to be able to easily see if and when the car is not functioning properly. 

 
## Solution Approach
### Measurements
To measure the speed of the car, the Accessport will take a reading of the engine speed about every half second. This means we will have the speed of the engine over time, and since the speed of the engine is directly connected to the speed of the transmission in a manual car, this means we essentially have the speed of the car vs time. 
The engine health data will be collected in the same way, as values for each parameter with respect to time. They can then be graphed over time to see how they were affected throughout the pull.
The data will be recorded and collected by the Accessport while driving, and then later uploaded to a laptop. Below is a screenshot that shows a brief preview of what the dataset looks like. 
 
![image](https://user-images.githubusercontent.com/98134590/212396495-a31ebb77-6d71-4208-8847-a5e35b3780c7.png)


This specific csv was logged from the car at slow driving speeds. The first header row shows the labels of all the parameters that are being monitored, and each row is a recording of all the parameters. 

### Algorithms
To process the data, we will read in the csv and store every row in a DataFrame. This will make it easier to store, modify, and access the data because it will be stored with columns as features and rows as values in time. 
One algorithm that needs to be implemented will be filtering out the data such that we can see just the pull. This will be done by finding when a pull started and ended, and then selecting those rows. To find when a pull started and ended, we decided to look at the “Throttle Position” parameter in the dataset. This provides the most accurate start and end time, because it is when the car’s pedal is fully depressed into the ground. The outline of the algorithm is as follows:

    For each row in Dataframe:
        start ← first instance of Throttle Position==100
        End← iterate from start until Throttle Position<100:
        Pulls ←Filter rows where start<rows<end`

We can then store all the pull DataFrames in a pull array:
    For each pull:
        pullArray.append(pull)

Another algorithm will be to center the data such that the pulls are start at the same time. This is necessary because each dataset starts at 0 seconds, and the pulls happen at different times. So each pull’s time values will start at different seconds. For example, one pull might go from 5 to 8 seconds in the dataset, and another could go from 13 to 16 seconds, and another could go from 6 to 9 seconds. The pseudocode for this algorithm is as follows:

    For each pull in pullArray
        startTime←pull[0]
        For each row  in pull:
        row[Time]=row[Time]-startTime

We have to do the same for the RPM axis as well, because not all pulls started at the exact same RPM. We have to do this because if one pull started at 2800 RPM instead of 2500 RPM, it will reach it’s peak RPM sooner, making it look like it went faster. In reality, it just had a “head start” of sorts. You can think of a 100-meter race, where some participants started 10 meters ahead of everyone else. They all finished at the finish line, but the runners that had a head start finished sooner (obviously). What we are doing with the dataset would be as if we recorded the time it took the regular runners took to get to 10 meters before the finish line, and then compared that to the total time it took the head start runners to finish normally. This makes the race a 90-meter race, but a more even comparison to the runners.  The pseudocode for this algorithm is as follows:

    For each pull in pullArray
        startRPM←pull[0]
        For each row  in pull:
        row[RPM]=row[RPM]-startRPM

The last algorithm involves averaging the pulls so that we have a single pull for each modification. We need to do this because each modification had multiple “trials” in order to make the data and experiment as accurate as possible. There are many uncontrollable factors such as wind, road conditions, and perfect throttle timing that can affect the pull. Therefore, we decided to run multiple trials for each modification and average the values. 
Before averaging however, we must group the data according to which modification the dataset was taken from. The sudo code for that algorithm is below:
Note: This assumes that the datasets are organized numerically with each modification being a group up to 10, and each modification starts as a factor of 10. I.e. First mod would be datasets 10,11,12,13, and the second modification would be datasets of 20,21…27. 

    For i in numberOfModification
        For each pull in pullArray
        if pull[Number]<(i*10)) 
        pull[Number]=i

Then, we can average the data, as well as dividing it up into an array for each modification.

    For i in numberOfModification
        ipull←pulls[Number= i].groupby(points).mean() `
        ave_pulls.append(ipull)

### Models
Once the data is recorded and processed, it is ready to be graphed so that users can easily see which modification provided the best improvement in speed. We will graph this by plotting the average pulls with respect to time. 
All the health graphs will be plotted as well. Since they are part of the same DataFrame as the RPM data, they have all already been recorded, pre-processed, and averaged. Making a model is as simple as plotting that feature vs time. 
Actual screenshots of the graphs that were produced will be shown in later sections. 


## Results 
Below are screenshots of the graphs created. These are also available as online, interactive graphs upon running the code.

### Speed Graphs
Graph 1: Graph of all data before any wrangling or processing
 
![newplot(12)](https://user-images.githubusercontent.com/98134590/212399886-552a7e96-4b0b-4635-a5f9-4bc04eb5489b.png)

Graph 2: Graph of all data after filtering out pulls and centering it at 0 seconds
 
![newplot(14)](https://user-images.githubusercontent.com/98134590/212399925-57f5e78b-0ec5-46dc-b765-063608e1b2f4.png)

Graph 3: Graph of all data after centering both time and RPM
 
![newplot(15)](https://user-images.githubusercontent.com/98134590/212399959-dd60098f-639f-49bd-b49d-ff05f3cb5df7.png)


Graph 4: Same graph but adding start and end lines to indicate start and end of test pull
 
![newplot(4)](https://user-images.githubusercontent.com/98134590/212400043-73f99805-91fb-4cc4-8bdd-bbbb51449f55.png)




Graph 5: Final averaged graph of dataset 1 and dataset 2.
 
![newplot(5)](https://user-images.githubusercontent.com/98134590/212400151-d157ffd3-c598-4356-8fff-e7f3fdc26437.png)


Graph 6: Rolling averages of raw data
 
![newplot(16)](https://user-images.githubusercontent.com/98134590/212782508-19f68c59-c804-44d4-b1e2-fa3ca5e3639c.png)


Graph 7: Rolling averages of pulls
 
![newplot(17)](https://user-images.githubusercontent.com/98134590/212782518-8191929b-4eee-48de-a7f8-427066748a89.png)


Graph 8: Rolling averages of 2 datasets
![newplot(18)](https://user-images.githubusercontent.com/98134590/212782529-057fb9b2-3f13-4ba1-8316-b2e41d2e6d25.png)
 
### Health Monitoring Graphs
Graph 9: Ideal values for Boost
 
![newplot(8)](https://user-images.githubusercontent.com/98134590/212400504-b9f7483d-d29f-4701-9484-c4d3728fbca6.png)


Graph 10: Ideal values for Feedback Knock (0 is best)
 
![newplot(19)](https://user-images.githubusercontent.com/98134590/212782550-488a5de5-5737-49c9-91f3-3513f596f803.png)


Graph 11: Ideal Air/Fuel Ratio learning numbers (0 is best)
 
![newplot(6)](https://user-images.githubusercontent.com/98134590/212401063-0b50791f-d592-4341-8008-2e1a4ab1027b.png)


Graph 12: Ideal Boost Error (0 is best)
 
![newplot(11)](https://user-images.githubusercontent.com/98134590/212401301-acde7c98-b339-4edf-a86f-bd7646a11001.png)



Graph 13: Ideal DAM – Dynamic Additive Multiplier (16 is best)
![newplot(20)](https://user-images.githubusercontent.com/98134590/212782559-cf6318cc-e81c-4934-bc1d-d2104d9ea654.png)



Graph 14:  Ignition Timing
 ![newplot(10)](https://user-images.githubusercontent.com/98134590/212401342-a1ce38f2-3360-4646-ad95-c16b9c5c0e26.png)

### Speed Analysis Conclusion
The main graph to reference for speed analysis is graph number 5. This is the graph that plots the averages for dataset 1 and 2, the main modification groupings that we are comparing. The graph clearly shows that dataset 2, or the Advanced timing group preformed better then dataset 1, aka the delayed timing group.
This supports our hypothesis that advancing the ignition timing of the engine will increase the speed at which the car accelerates. 

### Speed Analysis Discussion
The approach we used was strong because we averaged many trial pulls for each dataset. We tried to control the greatest number of variables while testing, such as weight, location, hills, etc. Since we could not control every variable, multiple pulls were done on different days so that it would even out any outliers or uncontrollable variations caused by other conditions. This makes the averages for each dataset very strong, and therefore supports our conclusion very well.
One way we could strengthen this test and conclusion would be to have more datasets with even more variation in timing. For example, we could have a dataset that has a DAM of 8. (Dataset 1 had DAM of 13, and Dataset 2 had a DAM of 16). A DAM of 8 would make the engine ignition timing even later then the other datasets. This would provide even more strength to the conclusion that advancing ignition timing speeds up the car because we could see a trend of ignition timing vs acceleration. 

### Speed Analysis Future
The obvious next steps for the speed analysis would be to finish more modifications on the car and produce more data. This would allow us to make compare the effects of each modification, and then determine which is the best for speed. Unfortunately, as stated before, multiple uncontrollable circumstances prevented the car from both being modified and preforming pulls to get data. However, we still plan on doing these modifications in the future, and the code that was made to compare the pulls will be used to evaluate each modification’s effects.

### Health Analysis Conclusion
There was no hypothesis for the health portion of the graphs. We just wanted to make sure that none of the modifications made the car go out of ideal values. So, each of the health graphs are looked at for lines out of ideal values. 
-  DAM: Dataset 1 had values outside of the ideal range. This was to be expected for this dataset, as this was exactly what we decided to change to modify the ignition timing. So this is not an issue.
- Boost Error: Both datasets had values outside of ideal for Boost Error. We did not know about this before, and this has led to an ongoing investigation to what could be causing this to happen. Boost Error is the target boost minus the actual boost values. Graph 12 shows that about halfway through both pulls, the boost error starts to increase, eventually reaching a peak value of about 3. This means that halfway through the pull, target boost (the amount of boost that the car is supposed to be making) was not being met, so the car was making less boost then it was supposed to. Vacuum leaks, bad fuel injectors, failing turbo, and others could all be possible causes of this. 
The rest of the graphs had values that were all inside the ideal range.

### Health Analysis Discussion
The approach used for the health graphs was strong because, like the speed graphs, they were averaged from many pulls. Also, ideal ranges were researched from reputable sources so that we knew what is in range and what is not.
One weak point for this approach is that only the values during the pull are analyzed. Ideally, you would also analyze regular driving to get a full picture of the health of the engine. For example, you might want to know the Air/Fuel Ratios of the engine at idle, because lean values at idle could strongly indicate a vacuum leak.

### Health Analysis Future
One improvement that we want to make a scale from “good” to “bad”, instead of just a binary “in range” or “out of range”. This would give a lot more information to the user, as they could see if the values are close to being out of range, or if they are in the perfect spot. A prime example is Feedback Knock. Ideally, you want zero Feedback Knock, because this means the engine is not detecting any knock whatsoever. (Knock is very bad). However, documentation states that values from 0 to -4 of feedback knock is not catastrophic. Those values could indicate the engine detecting noise from other sources, such as road vibrations. However, they are still not as good as zero, and should be investigated to make sure that the engine is not producing actual knock. Values below -4 are almost certainly indicating actual engine knock. The improved graph would show values at 0 as green, values between 0 and -4 as yellow, and anything below -4 as red. This would provide a much for clear indication of the health of the engine.

### Time Series Analysis
We tracked rolling averages in graphs 6,7 and 8. A rolling average, sometimes referred to as a moving average, is a metric that calculates trends over short periods of time using a set of data. Specifically, it helps calculate trends when they might otherwise be difficult to detect. For instance, if your data set includes many points where the numbers shift up and down drastically, you might not see whether it trends up or down over time.
We used these to see the graphs without as much variation from point to point. However, no new conclusions could be drawn from this, as the data is very similar to the averaged data that we already had.
For data wrangling and filtering out pulls, we found it more accurate to use throttle position as a measurement for the start and end of pulls, instead of using a series matrix. The series matrix did not give us specific enough results which would allow us to identify where the pulls began and stopped. This is mainly due to the fact that for each drive the amount of time before executing the pull is different and hence the average RPM over that timeframe is going to display different trends for every drive.

## Related Work
This project does not have any related work that we are aware of. We referenced Cobb’s documentation on engine tuning to learn about ideal values for engine health, but they did not analyze graphs like we did. This means our solution is very unique, and we actually plan to continue using our program to test more modifications.

## Conclusion
The program that we made does a very good job of taking in data from the Accessport, processing that data, and producing graphs that you can use you easily see performance and health of a WRX. This could be a very useful program for car enthusiasts, yet it is unique and most likely one of a kind. We are very happy with the results of the program and the graphs that it outputs. 

The only change we would make to this project would be more data. With more modifications and data, we could simply run the program with more csv files and see all the performance and health impacts of each modification. We plan on doing this in the future, however for this project report we do not have this data yet. So, for now, we can only conclude that advancing the ignition timing of the engine form a multiplier of 13 to 16 will make the car accelerate faster. It also has no impact on the car’s health that we know of.

Another insight we gained from this project is that the current car is not making the mount of boost that it is supposed to be making at high RPM speeds. This is something of concern for the health of the car and will be investigated further.


## Sources Used
* Cobb tuning documentation –https://cobbtuning.atlassian.net/wiki/spaces/PRS/pages/71991532/Map+Notes+for+2002-2005+WRX 
* Cobb datalogging documentation –https://www.cobbtuning.com/subaru-data-logging-overview/ 
* Pandas Library and documentation- https://pandas.pydata.org/ 
* Plotly Library and documentation - https://plotly.com/ 

## Glossary of Terms 
**Accessport**: A device used to communicate with both a car’s ECU and a laptop. Plugs into the car via OBD-2 port, and into the laptop via USB.

**Datalog**: The raw data that the Accessport records while driving.

**Pull**: Action of driving a car at full throttle - when the car is accelerating as fast is it can. In this project, “pull” is also used to describe the subset of data from a datalog when the car is doing a pull.

**WRX**: A car that was used for the testing. Stands for World Rally Experimental. 

**Ignition Timing**: The setting which tells the computer when to trigger the spark plugs in the engine. Higher value means sooner timing, so spark plugs firing earlier.

**ECU**: Electronic Computer Unit. This is the “brains” of a computer, it tells the engine how to run.

**OBD-2**: A plug in that goes to the car’s ECU. It is like a USB port but for cars.

**RPM**: Number of Rotations per Minute. This measures how fast an engine is spinning.



