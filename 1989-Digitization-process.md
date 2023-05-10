# 1989 Digitization Process

This document contains the process and notes of the 1989 Digitization Process.

## Prior work

Kelly used Omipage to digitize the 1989 pdf from the DART_IRL folder. Given the document's size she had to do this by splitting the pdf and merging the final product together.

This was then run through OCR python Script and the outcome was the file 1989_OCR_Digitized.

## Prep work

I made a folder in the the Python Script Folder called "1989" where I copied the Address_ID and pngwork and renamed them "Address_ID_1989" and "pngwork_1989." These two files will be modified to run the 1989_OCR_Digitized data.

## Order

1.  Pdf2Jpg.py (complete - Antonio/ Kelly)
2.  OCR.py (complete - Kelly) the output for this file is a txt document. I did not re-run/ modify this script because the output has already been created -- 1989_OCR_Digitized data
3.  pngwork (complete - Kirsten and Prof. Buzard)
4.  Address_ID.py (need to do)

## pngwork.py

To get Address_Id to work for the 1989 data, I need the 1989 equivalent for cattLabs97.csv which is created by pngworks (07/25 meeting)

### Lines 1 - 22

**Lines 1-12** are importing the packages needed to run this script

**Lines 16-18** reads in 3 files: cattell-all.dta, field.dta, Labs1998.csv

> changed line 16 `cattellLabs = r"G:\MAX-Filer\Collab\Labs-kbuzard-S18\Admin\ramosRivera\T-Burk\PngData\cattell-all.dta"` to the new location `cattellLabs = r"G:\MAX-Filer\Collab\Labs-kbuzard-S18\Admin\ramosRivera\cattell-all.dta`
>
> changed line 17 `pngField = r"G:\MAX-Filer\Collab\Labs-kbuzard-S18\Admin\ramosRivera\T-Burk\PngData\field.dta"` to the new location `pngField = r"G:\MAX-Filer\Collab\Labs-kbuzard-S18\Admin\ramosRivera\field.dta"`

#### Cattell-all.dta (line 16)

Contains 18 variables: Parent ID (new) *(referring to parent facility)*, year, parent ID (Cattell original) *(referring to pdf scans parent facility ID)*, Parent name, Facility name, Facility ID (Cattell original) *(referring to pdf scans facility ID)*, Facility ID (new), zipcode *(the zipcode the facility is in)*, Facility level, user, prof, doct, tech, parent name (alternative 2), parent name (alternative 3), parent name (alternative 4), state.

This file was taken from Ivan Png's website. I checked the contents and the file did not have any 1989 data. 

> the 1988 data in cattell-all.dta is the equivalent to the 1989 data. Code is changed to filter out all data pertaining to 1988. This was checked by opening up and matching the 1989 pdf to the 1988 cattell-all.dta data.

#### field.dta (line 17)

> commented out because it is not used to create cattLabs97.csv 

contains 5 variables: year, id, facility, field, subfield.

This only contains year 1997 and is from Ivan Png's website.

The website has 4 1989 files (saved in the 1989 folder):

-   field1989_orig.dta - field_name, subfield_name, field, subfield, id, id_letter, id_num, facy, hitech, submulti.

-   field1989-prep.txt

-   field1989_raw.dta - field_name, subfield_name, id, facy, id_letter, id_num

-   field1989.xlsx - Field, subfield, id1, id2


#### Labs1998.csv (line 18)

This line was commented out because it's never used again. 
This data came from the work on prof. Buzard's published paper.

**Lines 20-22** sets the local variables

> Lines 18, 21, and 22 were commented out. Line 18 gives the path the name "BuzzardPoints", line 21 reads in field.dta which is not needed in this script, and Line 22 reads BuzzardPpoints into the object readBPoints. readBPoints is not used or found again in the script.

### Lines 25 - 31

> Background on *cattel_corr_list.dta* - Antonio found some mistakes in Ivan Png's original data. Png had an RA (Xi Xiong, xx646\@nyu.edu) fix it and emailed this file on 2/14/2021.

In 1989 there were no corrected data therefore this section and all sections dealing with cattel_corr is not necessary but if ran does not harm the outcome.

**Line 25**

I changed `cattLab97 = readCattell[readCattel['year'] == 1997` to `cattLab89 = readCattell[readCattel['year'] == 1989`. This creates the equivalent of cattLabs97 by selecting 1989 instead of 1997.

**Line 29 - 31**

reads in Png user column correction data and set the local variable corrUsrData. I changed this cluster to include the year 1989 instead of 1997.

### Line 34 - 57

**Line 34 - 36**

This cluster codes column "ID' in png data and corrected png data to match Prof. Buzard data's cattel id structure. This changes the 'facility' column thorough the [astype()](https://www.askpython.com/python/built-in-methods/python-astype) command that enables the users to set or convert the data type of an existing data column in a dataset or a data frame.

> changed years from 97 to 89.

**Line 38-40**

Removes '0' from the facility and replaces it with nothing using the [.loc[]](https://www.askpython.com/python-modules/pandas/python-loc-function) command. This command extracts data values from a dataset.

> changed 97 to 89

**Line 42 - 46**

helper function to add decimal to 'id' column values.

> changed 97 to 89

**Line 48 - 50**

creates a new column with a combination of 'ID' and 'level' this is renamed as 'BuzID' :))

> changed 97 to 89

**Line 52-57**

removes decile for whole numbers in the new column "BuzID'

> changed 97 to 89

### Line 61 - 117

Helper function that creates new column in cattLabs and corrUsr data to have a shared index for both.

### Line 119 - 138

**Line 119 - 121**

creates a new column that applies the helper function, [.apply()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.apply.html), to creates a string that can be converted to int

> changed 97 to 89

**Line 123 - 129**

changes the data type of corr_id to int (float) using the [astype()](https://www.askpython.com/python/built-in-methods/python-astype) function.

Sets index for cattLabs and corrUsr data to be new corr_id column to make indexing between both easier

> changed 97 to 89

**Line 132 - 138**

Corrects cattLab data using corrUsr data

> changed 97 to 89

### Line 140 - 147

**Line 140 - 142**

Saves the corrected published data to a csv.

> saved cattLabs89 to the 1989 folder.

I stopped at line 142 after cattLabs89 was created because the rest of the script is irrelevant towards making Address_ID run on the 1989 data. The rest was deleted

## Address_ID.py

### Inputs

-   cattLabs89 - created in pngwork_1989.py

-   OCR_Result.txt = 1989_OCR_Digitized

### Line 13-90

This section is all of the helper functions that will convert the data into numbers and manipulate the data to be listed in a sequential format.

**Line 13- 17**

This loop is a helper function that determines if the ID within the string form the extracted data is an HQ.

This loop uses the bool() function that returns the boolean (data type: 1 = True, 0= false) value of a specific function. In this function it ask python to search the data for expression patterns and hold it if it is there.

[A-Z]{1} - matches any alphabet from a to z to it's left one time

[0-9]{1} - matches any number 0-9 to it's left one time

[0-9]{1,0} - matches any number 0-9, 0 to 1 times.

searched expressions could include A1 or A12

[regex cheat sheet](https://www.dataquest.io/wp-content/uploads/2019/03/python-regular-expressions-cheat-sheet.pdf)

**Line 19 - 26**

This loop is a helper function that takes a string from the extracted data and update its identification code if it is not an HQ.

This function is tell python to search for data in the string that has a single ., a number from 1-9, and a following number 0-9. If this is identified then it tells python to fix the code by returning a copy of the string with leading characters removed and if the data does not fit the search criteria then to return the same.

Searched expressions could include .1, .10, .12, ...

**Line 28-34**

This loop is a helper function for turning facility names into a regex used to find addresses.

**Line 36-46**

This loop is a helper function to see if an ID at a certain position is the ID that should be at that position. The id_check function sees what of the three possible ID forms the ID is in and returns 0 1 2 to mark the form.

The function is telling python to search for any phrase that has any letter A - Z followed by 1 to 4 numbers ranging from 0 to 9 followed by a "." and 1 to 3 numbers ranging from 0 to 9. Then for these phrases return back the marker 0. The 0 marks the IDs of the form (letter)(number)(decimal point)(number). I assume the phrases could look like A12.3, A0123.021, etc.

Then the function tells python to search for one letter A-Z followed by 1 to 3 numbers ranging from 0-9. Then for these phrases return back the marker 1. The 1 marks the IDs of the form (letter)(number).

The the function asks for all other phrases that do not match the first two to be returned as 2.

**Line 49 - 79**

The function check_order sees if x id inputted is either the same letter with number being either +1 or +.1 or different letter with number 1 as y id inputted.

The first part of this function defies x_num, y_num, x_letter, y_letter, x_num_int, and y_num_int:

-   x_letter = all of the b values of the ordered pairs using the definition (a, b)

-   y_letter = all of the a values of the ordered pairs using the definition (a, b)

-   x_num = takes elements 1 to the end of the list (guess)

-   y_num = takes all elements before 1 (guess)

-   x_num_int = turns x_num into integers

-   y_num_int = turns y_num into integers

the function then tells python that if x_letter = y_letter and if there is a "." in the string of x and in the string of y then contruct x_dec by splitting the string when the point is found and move one space to the left (or -1) and transform the into numbers. If x_dec is equal to y_dec +1 then, good_form is true. If it is not then good_form = false.

Purpose of this function is to order the addresses (i.e A8, A5, A101 -\> A5, A8, A101)

**Line 83 - 90**

This function, make_id, takes a string that should be in cattell ID form and returns what would be an appropriate sequentially next id.

make_id tells python to search for IDs of the form (letter)(number)(decimal point)(number) (same as form 0).

Then recreates the variable x_dec, which splits the string when the point is found and move one space to the left (or -1) and transform the into numbers.

Then creates new_ID, which keeps the b values the same (in the format (a,b)) and creates a new sting of using x_dec to create the sequential list of IDs.

### Line 92- 94

imports in cattLabs89.csv and reads it in as a data frame called cattLabs89 (11072, 20)

### Line 97 - 110

creates a data frame with facility names and Buzard et al (2017) IDS AND drop those not doing research.

This cluster of code removes 16 columns 'newid','year','id','cmpy1','facility','facy_newid','state','zipcode','level','prof','doct','tech','cmpy2','cmpy3','cmpy4','state_code'. Then it keeps coor_id, Facility_name, user, and BuzID.

This data frame is then exported to pngCatIDList89.csv in the 1989 folder.

### Line 114 - 118

This section imports text output from the OCR program.

Python first reads in the 1989_OCR_Digitized.txt from the 1989 folder and assigns it to the name text_path

> Received an error: UnicodeDecodeError: 'utf-8' codec can't decode byte 0x97 in position 202: invalid start byte. Talked to Jorge in the meeting and found the [error meaning](https://stackoverflow.com/questions/22216076/unicodedecodeerror-utf8-codec-cant-decode-byte-0xa5-in-position-0-invalid-s) and created a [solution](https://exerror.com/unicodedecodeerror-utf-8-codec-cant-decode-byte-0xff-in-position-0-invalid-start-byte/). Currently this change is made in line 117.

### Line 120-130

This section cleans up the OCR code that was imported. in the last section

**Line 120- 121**

This line removes the cattel user code to make identifying data easier

re.sub() - returns a string where all matching occurrences of the specified pattern are replaced by the replace string.

**Line 123 - 125**

This cluster removes all line breaks in the text string to have more effective regex matching.

-   \n is a new line. Line 124 tells python to replace all "enters" or line breaks with a space.

-   \t is a tab. Line 125 tells python to replace all tabs with a space.

**Line 128 - 130**

This cluster extracts Cattel identifier, establishment name, and establishment address with regex.

re.findall() - module is used to search for "all" occurrences that match a given pattern.

These lines search for the identifier, establishment name, and establishment address (telephone numbers) and extracts out all the texts that fit the criteria.

### 132-159

The section works to create the data frame id_fac.

**132-139**

This takes the parse data to convert establishment ids into the same format used by Buzard et at (2017) JUE paper.

The cluster of code creates an empty list called data_2. Then tells python that from the extracted data, x, hold all values that checkIF_HQ function created. The says x is the fix_code function of the extracted data and the hold data.

The out come is Data_2 adds x into it's data frame, this creates a list of 6098 observations.

**141-145**

This removes the ".Tel:" from the ending of data strings to make extracting addresses easier.

Creates a new empty data frame called data_3. Then tells python to take the data, x, and substitute all ".Tel:" with nothing. Then adds this list into the dataframe.

**147-154**

This section extracts facility ids and remove ids, leading white space, and trailing white space from data strings

First creates two blank data frames: data_ids and data_4.

Then python takes the x from data_3 and in data_ids it adds x to the end of this blank list using .append() and splits the data up. Then substitutes the split data with nothing. Then takes x again and strips the data of all empty spaces before and after the data.

The outcome is data_ids that hold all of the IDs and data_4 which is the data_4 which is data_3 without the extra blank spaces.

**156-159**

This creates a data frame that combines the IDs and the addresses.

This section tells pandas to create a data frame with one column called ids which contains the list data_ids and another column called 'data_string' which has all the addresses in data_4. This data frame is called id_fac.

### **162- 183**

**162-180**

This section checks ids and extract any that do not follow id pattern along with the last id to follow the pattern and count how many bad ones we have

Creates id_hold which is a variable with only A0 inside.

Then a blank data frame called creates bad_ids, a variable called bad_ids_count that has 0 inside, and a variable counter that has 0 inside.

Then tells python for i in data_ids[0:100]

-   counter will be counter +1 (moved over one)

-   z will be the id_check function on the i data in data_ids.

    if z = 0 or 1 AND check_order function is true for i and id_hold then

    -   print i + x

    -   print id_hold + xhold

    -   id_hold will be the data i

    -   print id_hold + "good"

    else

-   take the list called bad_ids and add the id_hold + good varibles in it.

-   take the list called bad_ids and add the i data inside it

-   for all of id_hold run the make_id function on it

-   Then print id_hold

-   then add bad_ids_count count the amount of bad ids.

**182-183**

Creates the data frame bad_ids_df.

This tells pandas to put pad_idsin a data frame.

### 185- 218

**185-210**

This cluster removed any special characters from the front of the data string and creates variables data_5 and data_6.

This tell python to take all of x in data_4 and if x has a "-" then x = x[1:]. if x=x then print x and print counter.

data_5 adds the printed x into it's data frame and counter is counter moved over one to the right.

This process is repeated taking x from data_5 to create data_6

**213-218**

this cluster removes excess white space from the data string.

creates the blank data frame data_7. Then takes x from data_6 then assigns all blank space to y. Then creates x which is uses the .join() function on y. The join() method takes all items in an iterable and joins them into one string. A string must be specified as the separator, in this case it is x.split(). the .split() function splits a string into a list. the default separator is any white space. Thus through this process all excess white space is removed and a new data frame, data_7, is created with all of x minus the extra white space.

### 221-223

Creates pandas data frame matching facility ids with firms name and addresses

defines the variable "dictionary1" which assigns the name BuzID to the list data_ids and the name data_string to the list data_7

Then creates dataFrame1 that makes dictionary 1 into a dataframe.

### 225-228

Saves dataFream1 to a csv.

**Saved dataFrame1 to a csv file in the 1989 folder called Address_ID89.csv**


## C_1989.py

The purpose of this script is to create the 1989 version of matched_data. That includes the variables coor_id, facility_name, user, BuzID, data_string.

PngCatIDLIST89 has varibles coor_id, facility_name, user, BuzID.

Address_ID89 has data-String but the variable data-String indlues the facility name with the address.

This script will create a CSV that will build off of pngCatIDList89 and create a new data_string.

### Trial 1

I tired using his script and it half way cleaned the data. I think this script was a extra sheet to put his first attempt code at.

-   File c-1989_Backup.py

### Trail 2 

I tried to modify C.py by adding all the relevant pieces of the Creation of Address_ID89.csv and pngCatIDList89.csv

This was going very well until I realized that those two files are different sizes.

-   Address_ID89.csv = 6098 observations

-   pngCatIDList89.csv = 9864

Final Decision: this c-1989.py and field_org.py were skipped

## Geocoder

The purpose of this script is to change the research lab addresses gathered and cleaned in Addresses_ID89 and turn them into coordinates in order to map them out. This will produce Geocoded-Ad1989.csv

Import final CSV file created in Address_ID89.py called MatchedID89.csv

### Part I: prepping MatchedID to get geocoded

This section will take out the state and zip-code, so that later in the map we can filter all addresses in a state or in a zip code. 

1. Create a separate column for States.
- line 24-53 takes out common two letter acronym that are being mistaken for states such as "PO" which stands for PO boxes. This allows for only states to appear when searching for two letter acronyms. I repeated this for common instances such as "AA" which is not a state but was being filtered as one. You have to be careful with initials like "CO" which could stand for Colorado or Company. 
- To find these filter states, run the two commands in line 24-53 and organize the results by size. 
- To find these filter States after running both of these commands and organized by size. By fixing doubles, you will reduce the amount of "missing" states because regex gets confused when there are multiple occurrences. 

> If there is a way to only catch the last instance, the command No_Doubles is not needed.

2. Create a separate column for Zipcodes

- this section uses regex to filter out 5 and 9 digit zip-codes. When I did this, 4 of my zip-codes accidentally too the sections of the address because the number was so long. These were fixed by hand. 

3. I added the separated zip-codes and states to Matched_ID89 as columns. After this is done, the new file is exported as a csv. 

### Part II: converting address into coordinates 

this section will not be done in Spyder and will require access to google sheets and using the package "Google Awesome table"

1. Upload or convert the file created in the last section into google sheets. 

2. On the google sheet, go to the Extension tab located at the top -> Add-ons -> Get Add-ons. Then search up the package "Google Awesome Table" and add. 
    - Google Awesome Table uses an API for google maps 
    - It will take large amounts of Addresses and convert them into latitude and longitude Coords.

3. Highlight the column called Addresses then go to extension -> Geocode with Google Awesome Table. **Do not close ~30 minutes**

4. In a new column, label the column Coordinates and in the first row with a long and lat value, write =CONCATENATE(J5, ",", K5) this will combine the lat and longs created by Google Awesome table into coordinate values. 

5. Make a map using google awesome table. From the map, correct the addresses that show up in different countries. these addresses are most likely showing up because the address taken out includes the parent company address that is located in a different country. I fixed these by deleted the parent company. Then using the state function check to see that each address is in its respective state. 

6. wrong address can be fixed by hand by googling the address in google map and copying the coordinates. There is not a lot, in 1989 there were 18 wrong addresses and most were due to typos. 

7. export to CSV. 

### Part 3

import the csv file created from google sheets back into Geocoder89.py and run lines 92 to 230 making sure to change all years to the correct year. 

## Shapify_1989.py 

The purpose of this script it to convert the geocoded csv file into a shape file. To do so, import the Geocoded-Ad89.csv and run the script changing nothing. This will produce labs1989.shp. 

## MapAttempts.py 

The purpose of this script is to create a map of the continental US with all addresses plotted. 

The map used was map attempt 4. This produced the best map using the package Follium and pandas. This map also has a pop up feature that allows each point to have a tag with the facility name. 
- to make this I used the file Geocoded-Ad1989.csv. 

The other map that was made was to upload the shape file made in shapify.py into ArcGis. 