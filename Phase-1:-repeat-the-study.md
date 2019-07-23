First step is to use the HydroShare resources to run the code and repeat the study.

### Part 1: run prepare_flood_events_table.ipynb
I downloaded the "script for processing street flood reports" resource and tried to run the "prepare_flood_events_table" jupyter notebook on my local machine.
* error: ModuleNotFound db_scripts.main_db_script 
* I just commented it out -- maybe we don't need it
* Next error: file not found
* Changed file name to STORM_data_flooded_streets.csv
* Next error: in line cds['dt'] = pd.to_datetime(cds['dt']) . TypeError (???)
* replaced STORM input file with newer version from github -- fixed the error!
* Next error: Unknown db_filename -- this was what I commented out at the beginning
* I commented out the lines connecting to and writing to the sqlite database
* error: incorrect syntax with print -- changed from 'print d' to print(d)

* In the fourteenth code block, commented out

      # con = sqlite3.connect(db_filename)
      # cds.to_sql(con=con, name="flood_events", if_exists="replace")
  
  The code still ran and produced CSV file flood_events.csv.

### Part 2: run make_dly_obs_tbl.ipynb
Still on local
* error: syntax error in " print df.shape"
* I commented out those lines
* Next error: unable to open database file
* went back to first code chunk and changed hard-coded path
* Next error: at "rain_prev_3_days.plot.box()" ImportError: matplotlib required for plotting
* Skipped it. Maybe I just can't plot.
* There are some FutureWarnings, but I'm ignoring them

* Clone hr_db_scripts from https://github.com/UVAdMIST/hr_db_scripts.git and replace old, empty hr_db_scripts from https://github.com/uva-hydroinformatics/flood_data with the UVAdMIST one.  Then the first code block will run.

### Part 3: run by_event_for_model.ipynb
* error: no module called matplotlib
* commented it out
* error: no module called focus_intersection
* commented it out
* error: no module called db_scripts
* copied db_scripts and hr_db_scripts from the github repo into my working folder
* error: no module called bs4 [this is in one of the hr_db_scripts files]
* might have to do a pip install BeautifulSoup4 in the container
* error: cannot connect to database
* comment it out, I don't think we need it anyway
* error: in "jqn = flood_df[flood_df['event'].str.contains('Joaquin')]" no object called flood_df
* idk, I commented it out
* error: file not found. changed "nor_daily_observations" to "nor_daily_observations_standalone.csv" and commented out the line trying to read from the database
* had to change data_dir='.' in order to write output scripts

### combine_geog_env_data.ipynb
* need to

      pip install requests
      pip install bs4
      pip install pandas
      pip install sklearn

### prepare_flood_locations_table.ipynb
* need to

      pip install matplotlib