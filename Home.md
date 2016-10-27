# # Welcome to the STELETO wiki! More details to come...
STELETO is a simple command line application to convert tabular (delimited text) data into other textual formats, via a custom template. It takes a data file as input, applies the specified template and creates a text file as output.

Some example comma-delimited text input (save as 'c:\temp\mydata.csv'):  

reference,name,quantity  
A1234,apples,5127  
A2345,bananas,235  
A3456,pears,8756  

An example template to be applied to each row in the input data (save as 'c:\temp\mytemplate1.stg'):  

// start of the template  
delimiters "{", "}"  
RECORD(data, options) ::= <<  
Reference   : {data.reference}  
Description : {data.description} [{data.quantity}]  
****************************  
>>  
// end of the template  

Command to perform the conversion:  
STELETO -i:"c:\temp\mydata.csv" -o:"c:\temp\myoutput.txt" -t:"c:\temp\mytemplate1.stg" -f -d:","  

Contents of the resultant output file (c:\temp\myoutput.txt):  

Reference   : A1234  
Description : apples [5127]  
****************************  
Reference   : A2345  
Description : bananas [235]  
****************************  
Reference   : A3456  
Description : pears [8756]  
****************************  

Now an alternative template, to create XML from the same input data (save as 'c:\temp\mytemplate2.stg'):  

// start of the template  
delimiters "{", "}"  
HEADER(options) ::= <<  
<?xml version="1.0" encoding="UTF-8"?>  
<items>  
>>  
RECORD(data, options) ::= <<  
   <item>  
      <reference>{data.reference}</reference>  
      <description>{data.description}</description>  
      <quantity>{data.quantity}</quantity>  
   </item>  
>>  
FOOTER(options) ::= "</items>"  
// end of the template  

Command to perform the conversion:  
STELETO -i:"c:\temp\mydata.csv" -o:"c:\temp\myoutput.xml" -t:"c:\temp\mytemplate2.stg" -f -d:","  

Contents of the resultant output file (c:\temp\myoutput.xml):  
<?xml version="1.0" encoding="UTF-8"?>  
<items>  
   <item>  
      <reference>A1234</reference>  
      <description>apples</description>  
      <quantity>5127</quantity>  
   </item>  
   <item>  
      <reference>A2345</reference>  
      <description>bananas</description>  
      <quantity>235</quantity>  
   </item>  
   <item>  
      <reference>A3456</reference>  
      <description>pears</description>  
      <quantity>8756</quantity>  
   </item>  
</items>  