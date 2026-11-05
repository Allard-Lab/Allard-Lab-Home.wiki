Your **permanent files** will primarily live in three places: 
1. Your local machine (PC)
2. Your folder in `/n/data1/hms/cellbio/allard/lab/` on O2
3. Your folder in the AllardLab folder on research.files

If you are doing heavy bioinformatics work, you will also make use of your scratch folder. If you need to setup your scratch folder, follow the instructions [[here | Set up scratch folder on O2]]. 

## Some General File Management Guidance
* All sequencing data and other raw data received from companies or cores should be immediately backed up to research.files
    * There is a shared directory where we keep all these kinds of things

* Anything you have on your personal computer should be backed up to research.files as often as you can manage. 

## Transferring Files with FileZilla
FileZilla is a nice program to use to transfer files between your personal computer, O2, and research.files. It keeps track of whether the file transfers were successful or not. FileZilla works on both Mac and Windows.

Download and Install FileZilla from the developer website: https://filezilla-project.org

Your computer has to have research.files mounted on it. When you open FileZilla, the left side shows your local computer (including research.files if it is mounted) and the right side will show any remote server you connect to. 

To connect, fill in the Host, Username, Password, and Port at the top as follows:
* Host: transfer.rc.hms.harvard.edu
* Username: Your NetID
* Password: Your HMS password
* Port: 22

Click **Quickconnect**

If FileZilla is able to connect to O2, then you will see your files listed on the right side of the program. You can use both windows to navigate around and drag and drop files between the two locations

### Trouble-shooting
On windows, the FileZilla installer will sometimes be blocked by Windows Security. You have to go into the Security Settings to allow it to install. 