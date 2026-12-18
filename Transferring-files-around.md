Your **permanent files** will primarily live in three places: 
1. Your local machine (PC)
2. Your folder in `/n/data1/hms/cellbio/allard/lab/` on the O2 cluster
3. Your folder in the AllardLab folder on research.files

If you are doing heavy bioinformatics work, you will also make use of your scratch folder for **temporary files**. If you need to setup your scratch folder, follow the instructions [[here | Set up scratch folder on O2]]. 

You will use the program [FileZilla](#transferring-files-with-filezilla) to transfer files between your personal computer, the O2 cluster, and research.files.

## Some General File Management Guidance
1. All sequencing data and other raw data received from companies or cores should be immediately backed up to research.files
    * Raw data goes into the `research.files.med.harvard.edu/Cell_Biology/AllardLab/Shared/raw_data` directory
2. All presentations, including lab meeting presentations, should be uploaded to research.files so that other lab members can use re-use slides and reference data - this includes lab meeting presentations
    * presentations should be uploaded here: `research.files.med.harvard.edu/Cell_Biology/AllardLab/Shared/presentations`
    * lab meeting presentations should be uploaded to the `lab_meeting` directory with the file name format "initials_YYYY_MM_DD"
3. Processed data (including analyses) should be uploaded to the `collaborations` directory, which is organized by organism
    * `research.files.med.harvard.edu/Cell_Biology/AllardLab/Shared/collaborations`
    * this is where any shared resources, such as genome references, transcriptomes, etc. can be found
    * when uploading shared resources, it is best practice to include a `README.txt` file that explains what is in the folder and how it was produced. This is extremely useful for writing methods sections months later

* Anything you have on your personal computer should be backed up to research.files as often as you can manage. 

## Transferring Files with FileZilla
FileZilla is a nice program to use to transfer files between your personal computer, O2, and research.files. It keeps track of whether the file transfers were successful or not. FileZilla works on both Mac and Windows.

Download and Install FileZilla from the developer website: https://filezilla-project.org

When you open FileZilla, the left side shows your local computer (including research.files if it is mounted) and the right side will show any remote server you connect to. 

To connect, fill in the Host, Username, Password, and Port at the top as follows:
* Host: transfer.rc.hms.harvard.edu
* Username: Your NetID
* Password: Your HMS password
* Port: 22

Click **Quickconnect**

If FileZilla is able to connect to O2, then you will see your files listed on the right side of the program. You can use both windows to navigate around and drag and drop files between the two locations

If you want to transfer to/from `research.files` with FileZilla, your computer has to be connected to it first (see [[Connect to research.files]]). 

### Trouble-shooting
On windows, the FileZilla installer will sometimes be blocked by Windows Security. You have to go into the Security Settings to allow it to install. 