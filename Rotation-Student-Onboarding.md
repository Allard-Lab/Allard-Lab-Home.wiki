## Welcome to the Lab!
You can find general information about the lab, including meeting times and lab links on the [[Home]] page. 

This page should help you get set up on most of the systems you will utilize as a rotation student in the Allard Lab. 

As you get started, keep in mind that we ask you to backup all your data, code, and files to `research.files` and formally write up any protocols you developed on eLabNext or Github *before you end your rotation*. If you end up joining us long term, you'll thank yourself! Otherwise, you will be ensuring that someone else can pick up where you left off and your hard work here won't go to waste. 

Digital on-boarding for access to the HMS Cluster and other resources takes many steps and can take a little bit of time. DM Elissa on Slack with any questions. 

## Initial Lab Things
### Ask Elissa to add you to the following services if you haven't been already:
* Slack
    * This is the best place to contact other members of the lab, especially for quick things like onboarding questions. 
    * The newest Wolfson-Allard Lab Meeting Schedule is usually pinned to the "general" channel. 
* Wolfson-Allard Listserv
    * We share this Listserv with the Wolfson Lab to organize social events and manage shared lab spaces
* Labsuit
    * We use [Labsuit](https://www.labsuit.com) to manage lab supplies and ordering
* GitHub
    * You're reading the docs on GitHub right now! But this wiki is actually public. In order to access private repositories in the [Allard-Lab GitHub](https://github.com/Allard-Lab), and to make your own, you will need to be added to the organization.  
    * Send Elissa the email address associated with your personal GitHub account, which should *not* be your Harvard email address (you should have a GitHub associated with your personal email address so that you don't lose access when you eventually leave the institution. You will be able to add your harvard email address as a secondary email on the account if you want)
* eLabNext
    * [eLabNext](https://elab.hms.harvard.edu/) is Harvard electronic lab notebook (ELN) system of choice
    * Use of eLabNext is entirely up to you - we ask that you maintain a detailed lab notebook _of some kind_, whether that is electronic or written (Corey will provide you with a physical lab notebook when you start)
    * Most lab members do not currently use eLabNext heavily, but some do. You will be able to access other people's notes and protocols on it - so even if you don't use it yourself, you might find access useful
* Benchling
    * We are currently playing around with using Benchling as our ELN 
    * If you want to join us in this experiment, make an account [here](https://benchling.com/harvard/signup) (similar to GitHub, it might be a good idea to use a personal email address so you can always access your account even after you leave Harvard)
    * You should be able to see the Allard Lab organization and request to join it from Benchling

### Set up VPN on your personal computer
HMS IT provides instructions [here](https://harvardmed.service-now.com/stat?id=kb_article_view&sysparm_article=KB0013509). A VPN allows you to access the HMS Network when you are off campus (similar to being logged into the Harvard Secure network). You will need to connect to it to log into our shared lab storage on `research.files` and it makes logging into O2 from off campus easier. 

### Ask for CITE Training
It is a good idea to get training to use the spinning disk confocal at [CITE](https://cite.hms.harvard.edu) sooner rather than later. It can take a few weeks to get fully trained. You can request training from their [website](https://cite.hms.harvard.edu) ("Request Microscope Training" button on the left). Fill out the training request form. You will need to give them some basic information about your project. It's okay if this is general. Include the following information:
* Sample Description: sectioned tissue or dissociated cells with autofluorescence and fluorescent staining
* Sample Mounting: coverslip mounted on a slide, cell suspension in glass-bottom Petri dish
* Experiment description: multi-channel z-stack imaging and large-image stitching

Don't worry, if you don't have your own samples we can help you prep some or lend you samples for practicing. 

## Getting Set-Up with HMS IT

### Request three things from Corey
Ask Corey to create an O2 account for you, add you to the hpc_allard group on O2, and to the Allard_Lab group on research.files. You can copy & paste and edit this email that he can use for IT, but he has to the be one to request it:
```
<<insert your name>> is joining my lab as a rotation student. 

Can you create an O2 account for them, netID <<insert your NetID>>? 

Please also add them to the hpc_allard account on O2 and the Allard_Lab group on research.files. 

Thank you!
```

When you're ready to start using O2, see the [[Introduction to O2]] page. 
To quickly test whether you have an O2 account, you can try to connect (replace `abc123` with YOUR NetID): 
```
ssh abc123@o2.hms.harvard.edu
```
If you can log in with your usual HMS password then you have an O2 account! If you can't log in, then one has not been made for you yet. 

And to see if you are in the hpc_allard group, try:
```
cd /n/data1/hms/cellbio/allard/lab
```

If you see permission denied, you are not yet added. 

#### For Non-HMS Students -  Activate your HMS Account
If you are not an HMS Student, you probably have a NetID unbeknownst to you. You can look it up by logging into [HarvardKey](https://key.harvard.edu) and clicking on **Manage Your Accounts and Services**. Scroll to the bottom of the page and you will see your **NetID**. You will need to send this to Corey and ask him to request a **sponsored role** for you. 

You will receive an email about activating your HMS account. Once you have it, you can proceed with the next steps. 

### Accessing research.files
Once you are added to the Allard Lab research.files group you can use our shared lab storage at `research.files.med.harvard.edu/Cell_Biology/AllardLab`. Official instructions are [here](https://it.hms.harvard.edu/service/file-servers-and-shared-folders). 

>[!TIP]
>You must either be on campus (Harvard Secure wifi) or connected using the HMS VPN to access research.files.

#### Connect to research.files on a Mac
1. Click on your desktop or a Finder window
2. Use the top menu bar to navigate to Go > Connect to Server
3. Input this location, but filled in with your NetID: `smb://abc1234@research.files.med.harvard.edu`
4. Select `Cell_Biology` from the list (yes, `Cell Biology` will also work, but best practice is to avoid spaces)
5. The Cell_Biology folder on research.files will now be mounted as a Volume on your computer, where you will only be able to see the AllardLab directory (and maybe the Salic_Lab shortcut)

>[!TIP]
>You can use the + button in the Connect to Server window to save this location in the permanent list

#### Connect to research.files on Windows
1. Open Windows File Explorer
2. Select "This PC" from the left side
3. Click the button with three dots (...) from the menu bar and select "Map Network Drive"
4. Enter `\\research.files.med.harvard.edu\Cell_Biology` as the Folder
    * You can check the `Reconnect at sign-in` to have your computer attempt to access research.files any time you log back in, but note that it will fail if you are not on Harvard Secure or VPN
5. Click "Finish"
6. Fill in your username as (replace NETID with your actual NetID): `MED\NETID` 
    * Fill in the password you use for all HMS sign-ins
    * Check the "remember my credentials" *only* if this is your personal computer that is password protected
7. Click OK
8. The Cell Biology directory will appear under "Network locations" in "This PC"

#### Set up your `research.files`

1. Once you are connected (see instructions above), make yourself a folder
2. Please try to keep *all* files and documents related to your research in the Allard Lab in this folder. As long as you have VPN set up, this ensures that you will be able to access it any time, as long as you have an internet connection. 
3. If you find staying connected to `research.files` too onerous to work exclusively on it (the reliance on an internet connection can make things slow), then set yourself up to easily back up your files to `research.files`. 

### Request Various Accounts from HMS IT
#### Required
[Dropbox Account](https://it.hms.harvard.edu/service/dropbox-business)
* ask Corey to add you to the [Allard Lab dropbox](https://www.dropbox.com/home/Allard%20Lab) once you have an account

#### Suggested
[Adobe Creative Cloud](https://it.hms.harvard.edu/service/adobe-creative-cloud)
* If you don't already have it, this will give you access to Photoshop, Illustrator, and Indesign

[Harvard AI Sandbox](https://it.hms.harvard.edu/service/harvard-ai-sandbox)
* The Harvard AI Sandbox gives you access to a nice set of models from OpenAI, Anthropic, and Google for free. This is in a secure environment that minimized security and privacy risks. Data entered into the Sandbox will not be used to train any vendor's large language models (LLMs). 
* This is a good way to start using AI if you've never really used it before
* You will have to complete AI training to get access

#### Available in Lab
We have a shared Alienware computer in the 3rd Bay meant to provide access to expensive or RAM-intensive programs, including:
* GraphPad Prism
* Adobe Creative Suite
* Geneious
* SnapGene

