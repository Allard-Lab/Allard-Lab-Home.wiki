## Create a Scratch Directory
If you do not already have a scratch folder, you will need to create one. Your scratch folder is located at `/n/scratch/users/<first_hms_id_char>/<HMSID>`, for example: `/n/scratch/users/a/abc123`. 

To create your scratch folder:
```bash
#run from a LOGIN NODE to create a scratch directory
/n/cluster/bin/scratch_create_directory.sh

#note the location of your scratch folder and update it in your .sh scripts 
```
Official O2 scratch directory docs [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2652045313/Scratch+Storage). 