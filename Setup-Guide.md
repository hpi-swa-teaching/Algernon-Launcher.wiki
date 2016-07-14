##System requirements
We officialy support only Squeak-4.6 and newer versions of Squeak.

##Installation Instructions
We recommend to drag and drop the [.sar-File](https://github.com/HPI-SWA-Teaching/SWT16-Project-06/releases/latest) into your image and then click "install sar file".  
###~ or ~
If you don't want to wait for the next release:  
1.   Make sure you have [metacello-work](https://github.com/dalehenrich/metacello-work) installed.  
2.   Load the project by running the following in your workspace:  
``` smalltalk
    Metacello new
       baseline: 'Algernon';
       repository: 'github://HPI-SWA-Teaching/SWT16-Project-06:master/packages';
       onConflict: [:ex | ex allow];
       load
```

## Activate Algernon (optional, if not installed using sar)
1. Activate the panel in the preferences:
  ```
  Tools > Preferences > Algernon
  ```
or execute
  ```
  Algernon activateAlgernon: true
  ```

2. Now you can toggle the Algernon panel using:

  Windows and Linux:  <kbd>Alt</kbd>+<kbd>Space</kbd>

  Mac: <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Space</kbd>

3. (optional) You can customize the keyboard shortcut :
  ```
  Tools > Preferences > Algernon
  ```
##Previous versions
[Here](https://github.com/HPI-SWA-Teaching/SWT16-Project-06/releases) you can find older versions of Algernon. 

