# Download
https://1drv.ms/f/s!AhXZBT_3txGjgkCFBevOkidL3AmT

# Tools
Handy tool for editing Sql Server Compact files (use the 4.0 version):
https://github.com/ErikEJ/SqlCeToolbox/releases

# Installation
## Deegree
### Standalone
Extract the zip-file and run the .bat- or .sh-file

Navigate to http://localhost:8080

### Tomcat
Copy the .war-file from the zip-file and place it in webapps-directory

Navigate to http://localhost:8080

## Subscriber
Make sure drivers for SQL Server Compact are installed on your windows-machine

https://www.microsoft.com/en-us/download/details.aspx?id=17876

Extract the zip-file and navigate to the Debug-folder

# Configuration

## Deegree

Create your workspace and service

http://download.deegree.org/documentation/3.3.20/html/

A nice tool for creating featureStores and sql from xsd:

https://github.com/JuergenWeichand/deegree-cli-utility

## Subscriber

Run Kartverket.Geosynkronisering.Subscriber.exe

Open the "Get ProviderDataset"-tab

Enter the connection-details for the server you want to connect to in the lower part of the screen and click "Get"

Select the dataset(s) you want to subscribe to and click "Add"

Select the "Datasets"-tab

Enter the URL to your Deegree-service in the ClientWfsUrl-field and click "Save"

Select the "Main"-tab

Select the dataset you want to synchronize from the drop-down menu and click "Synchronize dataset"

This might take a while, depending on the size of the dataset and whether the server offers initial (pre-generated) changelogs



