## Using a pre-trained Q values file
The sample Q values file inside _**resources**_ folder of **car222-all** can be used to directly run _car222_ in a race. This sample Q values file has been created from training **car222** in "**CG track 2**" for 65000 races. The file name of the Q values file contains the circuit name on which it was trained and it will be automatically picked up by **car222** if it is running on the same track.
If you have installed **car222** and it is listed in TORCS gui as an available car then all you need to do is :
 - place the Q values file [q_learner_CG track 2.txt](https://github.com/msk-repo-0x4d/SpeedThrill/blob/master/car222-all/resources/q_learner_CG%20track%202.txt) inside **$HOME/.torcs/drivers/car222/**
 - select **car222** for racing in TORCS
 - select "**CG Track 2**" in "Configure Race"