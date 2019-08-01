Working with Stronghold allows for some excellent abilities; chiefly, the ability to work from home and the ability to take advantage of slurm task management/distributed computing. However, this does not come without its drawbacks. One of the biggest issues is the time it takes to get from changing a line of code on a personal computer and getting that to run in Stronghold. 

## Artificial Data

If we were to somehow be able to create a set of 'test' artificial data with similar properties to our actual data, we could test machine learning code on that data before pushing it to the GitHub repo. 

We can do this by generating ~2,000 fake cases with the same number of features, named the same, and with a total average for each feature similar to that of our real data. This artificial data can be stored on a personal computer without worrying about violating HIPPA or causing a data breach as the only 'information' that could be gleaned is (1) the features collected (already known if you go to the clinic) and (2) the average or proportion of answers of each feature (would be reported anyway as it is aggregated data). With this in mind, we can go about creating the artificial data.