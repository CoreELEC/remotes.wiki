## Abstract

This tutorial shows how to copy files from an external storage medium to Kodi, using the Kodi File Manager.  
 
## Requirements
 
● USB Mouse   
● USB Flash Drive  
● LibreELEC or CoreELEC installed on TV Box  
● Optional: a USB Hub (ex: only one USB Port is available)  

## Basic instructions
 
### Preparations  
 
In Kodi, go to `Settings`:
 
  ![image](https://user-images.githubusercontent.com/49594656/119302688-24624380-bc2a-11eb-9705-2118d1e18a6b.png) 

Choose `Media`: 

  ![image](https://user-images.githubusercontent.com/49594656/119303091-c41fd180-bc2a-11eb-8a89-a312c9f80618.png)

Switch to `Advanced` (left click): 

  ![image](https://user-images.githubusercontent.com/49594656/119303256-0fd27b00-bc2b-11eb-8cf9-9df0a1d9257f.png) 

Select `General`: 

  ![image](https://user-images.githubusercontent.com/49594656/119303594-a43cdd80-bc2b-11eb-89ae-2ec33a63e16a.png) 

Enable:

● `Show  hidden  files  and  directories`  
● `Allow  file  renaming  and  deletion`  
 
### Prepare to  copy  
 
● Download  and  unzip  on  your  computer  the  required  files  and  copy  them  to  a  USB  Flash  Drive  (in  this  example:  rc_keymaps  and  MXQPRO4K)  
● Insert  the  USB  Flash  drive  into  any  available  USB  port  on  the  TV  Box  
● Insert  USB  Mouse  into  any  available  USB  port  on  the  TV  Box  
● Optional:  use  a  USB  Hub  if  only  one  USB  port  is  available  
 
 	 
### Copy files 
 
In `Settings` choose `File Manager`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119303849-01d12a00-bc2c-11eb-8899-c9a67d99e784.png)
 
Select `Add source`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304018-4066e480-bc2c-11eb-8e73-5279b6361515.png)
 
Click `Browse`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304047-4c52a680-bc2c-11eb-86b9-324a8868a42b.png)

Select `Home folder` then click `OK`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304085-5c6a8600-bc2c-11eb-8c22-05f3f096f0e5.png)
 
Accept default settings and click `OK`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304113-67bdb180-bc2c-11eb-9bf7-1d80c0f2a4bf.png)
 
Select _storage_:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304179-7efc9f00-bc2c-11eb-9848-398c4cdc2cbf.png)
 	 
Select `.config`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304218-8c198e00-bc2c-11eb-8454-9b5e645cd9b5.png)
 
Insert USB Flash Drive:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304252-9b004080-bc2c-11eb-9f22-21fe8e12fe44.png)
 
Select USB Flash Drive:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304283-a94e5c80-bc2c-11eb-801c-a65e1d02f1ea.png)
 	 
Ensure the destination folder is in the left pane, the files to be copied in the right pane:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304323-b53a1e80-bc2c-11eb-9f55-b7d4492c2550.png)
 
Select the file to be copied, right click and choose `Copy`:  
 
  ![image](https://user-images.githubusercontent.com/49594656/119304373-c551fe00-bc2c-11eb-9bf4-5babe6cb6831.png)
 
Select `Yes`:  
 
 ![image](https://user-images.githubusercontent.com/49594656/119304415-d3078380-bc2c-11eb-88cb-cc989b72e619.png)
  
Repeat until all files are copied to the correct location(s).  
 
### Locations
 
**AmRemote:**  
 
Many are familiar with this method, amremote typically gives a much better user experience with the bundled remotes that come with generic devices.
 
The file `remote.conf` needs to be saved in the following location:  
 
`/storage/.config/remote.conf`  
 
**Meson_IR:**
 
Meson_IR allows for using almost any IR remote controller with a device.  
 
The map file needs to be saved in the following location:  
 
`/storage/.config/rc_keymaps/KEYMAPNAME`
 
The configuration file needs to be saved as:
 
`/storage/.config/rc_maps.cfg`
 
and has to include the following content:
 
`meson-ir  *  KEYMAPNAME` 
 
### Disclaimer  	 
 
 All  information  provided  “ as  is ”  and  on  an  “ as  available ”  basis.  You  agree  that  you  use  the  information  included  in  this  how-to  entirely  at  your  own  risk.  
 
The  Maintainer  gives  no  warranty  and  accepts  no  responsibility  or  liability  for  the  accuracy  or  the  completeness  of  the  information  and  materials  contained  in  this  how-to.   
 
Under  no  circumstances  will  The Maintainer  be  held  responsible  or  liable  in  any  way  for  any  claims,  damages,  losses,  expenses,  costs  or  liabilities  whatsoever  (including,  without  limitation,  any  direct  or  indirect  damages  for  loss  of  profits,  business  interruption  or  loss  of  information)  resulting  or  arising  directly  or  indirectly  from  your  use  of  or  inability  to  use  this  how-to,  or  from  your  reliance  on  the  information  and  material  on  this  how-to,  even  if  the  author  has  been  advised  of  the  possibility  of  such  damages  in  advance.