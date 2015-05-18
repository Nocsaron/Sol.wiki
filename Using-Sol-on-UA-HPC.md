Using Sol on the HPC is a pretty straightforward process.  
To effectively use Sol, ensure that you have an xdisk of adequate size (outputs can be as much as 3x the size of the original DEM)  
If you wish to start Sol and then log out or disconnect from the HPC, you must run `screen`.  Look at [[Screen Guide]] for more information.

1. Use the following commands to load Sol  
`module load unsupported`  
`module load czo/sol/0.0.1`  
`source /unsupported/czo/czorc_csh` Note: if you use bash use `source /unsupported/czo/czorc`

2. Once Sol is loaded, copy your DEM into your xdisk
3. Download the <a href="https://raw.githubusercontent.com/Nocsaron/Sol/master/src/submit_hpc.sh">submit_hpc.sh</a> script to your xdisk  
`wget https://raw.githubusercontent.com/Nocsaron/Sol/master/src/submit_hpc.sh`  
You **must** edit the script in order to run correctly.  Proceed to [[Modifying Submit Script]] for more information.

4. Make submit_hpc.sh executable:  
`chmod +x submit_hpc.sh`

5. Run sol using the command  
`r.eemt.distributed [DEM] -s [Start_Year] -e [End_Year]`  
where 1980 <= year <= 2012

6. When the terminal screen stops updating and the end reads:  
> 100%Workqueue started with name nrcallahan_EEMT on port 9123  
Started at:  18May 11:35  
warning: this work queue master is visible to the public.  
warning: you should set a password with the --password option.  
you are ready to submit workers on the HPC.

7. Run submit_hpc.sh.  The standard command is:  
`./submit_hpc.sh -e -w [Run Time] -p username_EEMT -n 144`
